// === FULL MULTIPLAYER ADVENTURE GAME DEMO ===
// Requires: Node.js, Socket.IO, Phaser (client side)

// ---------------- SERVER ----------------
const io = require("socket.io")(3000);

let players = {};
let bosses = {
  goblinKing: { hp: 300, x: 400, y: 300 }
};

io.on("connection", socket => {
  console.log("Player connected:", socket.id);
  players[socket.id] = {
    id: socket.id,
    x: 100, y: 100,
    hp: 100, gold: 0, xp: 0,
    goblinKills: 0,
    inventory: [],
    abilities: { fireball: true, shield: false },
    cooldowns: {},
    skillPoints: 0
  };

  socket.emit("currentPlayers", players);
  socket.emit("bossData", bosses);

  socket.on("move", data => {
    players[socket.id].x = data.x;
    players[socket.id].y = data.y;
    io.emit("playerMoved", { id: socket.id, x: data.x, y: data.y });
  });

  socket.on("attackPlayer", targetId => {
    if (players[targetId]) {
      players[targetId].hp -= 10;
      io.emit("playerAttacked", { targetId, hp: players[targetId].hp });
    }
  });

  socket.on("useAbility", ({ ability, targetId }) => {
    const player = players[socket.id];
    if (!player.abilities[ability]) return;
    if (player.cooldowns[ability] && Date.now() < player.cooldowns[ability]) return;

    if (ability === "fireball" && players[targetId]) {
      players[targetId].hp -= 25;
      io.emit("abilityUsed", { caster: socket.id, ability, targetId, hp: players[targetId].hp });
    }
    if (ability === "shield") {
      player.hp += 20;
      io.emit("abilityUsed", { caster: socket.id, ability, targetId: socket.id, hp: player.hp });
    }

    player.cooldowns[ability] = Date.now() + 5000; // 5s cooldown
  });

  socket.on("attackBoss", bossName => {
    if (bosses[bossName]) {
      bosses[bossName].hp -= 15;
      if (bosses[bossName].hp <= 0) {
        io.emit("bossDefeated", bossName);
        // Reward players
        Object.values(players).forEach(p => {
          p.xp += 50;
          p.skillPoints += 1;
        });
      } else {
        io.emit("bossDamaged", { bossName, hp: bosses[bossName].hp });
      }
    }
  });

  socket.on("unlockAbility", ability => {
    const player = players[socket.id];
    if (player.skillPoints > 0) {
      player.abilities[ability] = true;
      player.skillPoints -= 1;
      io.emit("abilityUnlocked", { id: socket.id, ability });
    }
  });

  socket.on("disconnect", () => {
    delete players[socket.id];
    io.emit("playerDisconnected", socket.id);
  });
});

// ---------------- CLIENT (Phaser Example) ----------------
import Phaser from "phaser";
import ioClient from "socket.io-client";

const socket = ioClient("http://localhost:3000");

class AdventureScene extends Phaser.Scene {
  constructor() {
    super("AdventureScene");
  }

  preload() {
    this.load.image("player", "player.png");
    this.load.image("npc", "npc.png");
    this.load.image("boss", "boss.png");
  }

  create() {
    this.players = {};
    this.bosses = {};
    this.activeQuest = null;

    socket.on("currentPlayers", players => {
      Object.values(players).forEach(p => this.addPlayer(p));
    });

    socket.on("playerMoved", data => {
      if (this.players[data.id]) {
        this.players[data.id].setPosition(data.x, data.y);
      }
    });

    socket.on("playerAttacked", data => {
      console.log(`Player ${data.targetId} HP: ${data.hp}`);
    });

    socket.on("abilityUsed", data => {
      console.log(`${data.caster} used ${data.ability} on ${data.targetId}, HP: ${data.hp}`);
    });

    socket.on("bossData", bosses => {
      Object.keys(bosses).forEach(name => {
        this.bosses[name] = this.add.sprite(bosses[name].x, bosses[name].y, "boss");
      });
    });

    socket.on("bossDamaged", data => {
      console.log(`${data.bossName} HP: ${data.hp}`);
    });

    socket.on("bossDefeated", bossName => {
      console.log(`${bossName} defeated! Players gained XP and skill points.`);
    });

    socket.on("abilityUnlocked", data => {
      console.log(`Player ${data.id} unlocked ${data.ability}!`);
    });

    // NPC with branching dialogue
    this.npc = this.add.sprite(200, 200, "npc");
    this.npc.setInteractive();
    this.npc.on("pointerdown", () => {
      this.showDialogue([
        { text: "Greetings, hero! Will you help us?", next: [
          { text: "Yes, I’ll fight goblins.", action: () => this.acceptQuest("Goblin Hunt") },
          { text: "No, I seek treasure.", action: () => this.acceptQuest("Treasure Hunt") }
        ]}
      ]);
    });
  }

  addPlayer(player) {
    this.players[player.id] = this.add.sprite(player.x, player.y, "player");
  }

  update() {
    // Example movement
    if (this.input.keyboard.isDown(Phaser.Input.Keyboard.KeyCodes.LEFT)) {
      socket.emit("move", { x: this.players[socket.id].x - 5, y: this.players[socket.id].y });
    }
    if (this.input.keyboard.isDown(Phaser.Input.Keyboard.KeyCodes.RIGHT)) {
      socket.emit("move", { x: this.players[socket.id].x + 5, y: this.players[socket.id].y });
    }
  }

  showDialogue(dialogueTree) {
    dialogueTree.forEach(option => {
      console.log(option.text);
      if (option.next) {
        option.next.forEach(choice => {
          console.log(" - " + choice.text);
          choice.action(); // auto-run for demo
        });
      }
    });
  }

  acceptQuest(title) {
    this.activeQuest = { title, progress: 0 };
    console.log(`Quest accepted: ${title}`);
  }
}

const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  scene: AdventureScene
};

new Phaser.Game(config);
