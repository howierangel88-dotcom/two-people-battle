# two-player-battle
name": "two-player-battle",
  "version": "1.0.0",
  "private": true,
  "description": "Multiplayer shooter game with local and Wi-Fi play.",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "HOST=0.0.0.0 PORT=4203 node server.js"
  },
  "engines": {
    "node": ">=18"
  }
}

--- render.yaml ---
services:
  - type: web
    name: two-player-battle
    env: node
    plan: starter
    buildCommand: ""
    startCommand: npm start
    healthCheckPath: /
    autoDeploy: true

--- server.js ---
const http = require("http");
const fs = require("fs");
const path = require("path");
const crypto = require("crypto");
const os = require("os");

const PORT = process.env.PORT || 4173;
const HOST = process.env.HOST || "0.0.0.0";
const PUBLIC = path.join(__dirname, "public");
const DATA = path.join(__dirname, "data");
const RECORDS_FILE = path.join(DATA, "player-records.json");

function loadPlayerRecords() {
  try {
    return JSON.parse(fs.readFileSync(RECORDS_FILE, "utf8"));
  } catch {
    return {};
  }
}

const playerRecords = loadPlayerRecords();
let recordsSaveTimer = null;

function savePlayerRecords() {
  clearTimeout(recordsSaveTimer);
  recordsSaveTimer = setTimeout(() => {
    fs.mkdirSync(DATA, { recursive: true });
    const temp = `${RECORDS_FILE}.tmp`;
    fs.writeFileSync(temp, JSON.stringify(playerRecords, null, 2));
    fs.renameSync(temp, RECORDS_FILE);
  }, 120);
}

function recordFor(profileId) {
  if (!profileId) return null;
  playerRecords[profileId] ||= {
    name: "Player",
    points: 0,
    playerKills: 0,
    monsterKills: 0,
    wins: 0,
    gamesPlayed: 0,
    inventory: [],
  };
  return playerRecords[profileId];
}

function syncPlayerRecord(player) {
  if (!player || player.bot || !player.profileId) return;
  const record = recordFor(player.profileId);
  record.name = player.name;
  record.points = player.score;
  record.inventory = [...(player.inventory || [])];
  player.record = {
    playerKills: record.playerKills || 0,
    monsterKills: record.monsterKills || 0,
    wins: record.wins || 0,
    gamesPlayed: record.gamesPlayed || 0,
  };
  savePlayerRecords();
}

const MIME = {
  ".html": "text/html; charset=utf-8",
  ".css": "text/css; charset=utf-8",
  ".js": "text/javascript; charset=utf-8",
  ".json": "application/json; charset=utf-8",
  ".webmanifest": "application/manifest+json; charset=utf-8",
  ".png": "image/png",
  ".svg": "image/svg+xml",
};

const weapons = [
  { id: "scout", name: "Scout Rifle", color: "#d36f30", damage: 12, rate: 150, speed: 760, spread: 0.06, clip: 24, image: "/assets/scout-cut.png" },
  { id: "viper", name: "Viper Carbine", color: "#4d7c59", damage: 9, rate: 95, speed: 840, spread: 0.12, clip: 32, image: "/assets/viper-cut.png" },
  { id: "longshot", name: "Longshot", color: "#6aa35f", damage: 999, rate: 780, speed: 1050, spread: 0.006, clip: 5, oneShot: true, image: "/assets/longshot-cut.png" },
  { id: "burst", name: "Burst M4", color: "#70747a", damage: 10, rate: 80, speed: 820, spread: 0.08, clip: 30, image: "/assets/burst-cut.png" },
  { id: "grenade", name: "Frag", color: "#3b4035", damage: 55, rate: 900, speed: 430, spread: 0.04, clip: 3, explosive: true, image: "/assets/grenade-cut.png" },
  { id: "smoke", name: "Smoke", color: "#8f9b89", damage: 0, rate: 1200, speed: 360, spread: 0.03, clip: 2, smoke: true, image: "/assets/smoke-cut.png" },
  { id: "laser", name: "Laser Gun", shopItem: "laser", color: "#ff5151", damage: 18, rate: 70, speed: 1120, spread: 0.025, clip: 40, image: "/assets/shop/energy-rifle.png" },
  { id: "grenadeLauncher", name: "Grenade Launcher", shopItem: "grenadeLauncher", color: "#2f332d", damage: 120, rate: 900, speed: 610, spread: 0.03, clip: 6, explosive: true, blastRadius: 155, playerBlastRadius: 120, image: "/assets/shop/grenade-launcher.png" },
  { id: "autoGrenadeLauncher", name: "Auto Grenade Launcher", shopItem: "autoGrenadeLauncher", color: "#343832", damage: 54, rate: 95, speed: 560, spread: 0.1, clip: 36, explosive: true, blastRadius: 125, playerBlastRadius: 100, image: "/assets/shop/heavy-machine-gun.png" },
  { id: "c4", name: "C4 Explosive", shopItem: "c4", color: "#5f4d40", damage: 160, rate: 1100, speed: 360, spread: 0.02, clip: 1, explosive: true, blastRadius: 175, playerBlastRadius: 135, image: "/assets/shop/gate-keypad.png" },
  { id: "shotgun", name: "Shotgun", shopItem: "shotgun", color: "#8a5a30", damage: 10, rate: 620, speed: 720, spread: 0.42, clip: 8, pellets: 10, image: "/assets/shop/pump-shotgun.png" },
  { id: "guidedMissile", name: "Guided Missile", shopItem: "guidedMissile", color: "#8d9670", damage: 999, rate: 1600, speed: 420, spread: 0.01, clip: 1, explosive: true, guided: true, annihilate: true, blastRadius: 220, playerBlastRadius: 220, image: "/assets/shop/rocket-launcher.png" },
  { id: "tripwireGun", name: "Laser Tripwire", shopItem: "tripwireGun", color: "#ff2d45", damage: 999, rate: 520, speed: 1000, spread: 0.004, clip: 2, tripwire: true, image: "/assets/shop/tripwire-gun.png" },
];

const maps = {
  warehouse: {
    name: "Warehouse",
    colors: { sky: "#b9b2a5", horizon: "#d4c091", floor: "#a77c38", farFloor: "#40392f", wall: [126, 134, 126] },
    walls: [
      { x: 310, y: 160, w: 36, h: 250 },
      { x: 610, y: 310, w: 300, h: 38 },
      { x: 930, y: 120, w: 38, h: 260 },
      { x: 210, y: 520, w: 250, h: 38 },
      { x: 740, y: 560, w: 38, h: 210 },
      { x: 120, y: 110, w: 165, h: 34 },
      { x: 500, y: 118, w: 250, h: 34 },
      { x: 850, y: 485, w: 230, h: 34 },
      { x: 540, y: 520, w: 70, h: 160 },
    ],
    features: {
      rails: [
        { x: 115, y: 130, w: 780, h: 40 },
        { x: 545, y: 500, w: 500, h: 40 },
      ],
      storage: [
        { x: 135, y: 210, w: 150, h: 86 },
        { x: 980, y: 220, w: 90, h: 150 },
      ],
      stairs: [
        { x: 410, y: 390, w: 170, h: 70 },
      ],
      columns: [
        { x: 180, y: 150 },
        { x: 392, y: 278 },
        { x: 690, y: 172 },
        { x: 952, y: 470 },
      ],
      lamps: [
        { x: 240, y: 125 },
        { x: 585, y: 122 },
        { x: 880, y: 160 },
      ],
    },
  },
  desert: {
    name: "Desert Base",
    colors: { sky: "#8fb2bf", horizon: "#d9c187", floor: "#b7975d", farFloor: "#5f513a", wall: [174, 154, 107] },
    walls: [
      { x: 90, y: 90, w: 1020, h: 28 },
      { x: 90, y: 662, w: 1020, h: 28 },
      { x: 90, y: 90, w: 28, h: 600 },
      { x: 1082, y: 90, w: 28, h: 600 },
      { x: 190, y: 185, w: 150, h: 62 },
      { x: 425, y: 160, w: 180, h: 52 },
      { x: 760, y: 150, w: 155, h: 62 },
      { x: 258, y: 410, w: 240, h: 34 },
      { x: 650, y: 410, w: 260, h: 34 },
      { x: 535, y: 540, w: 120, h: 34 },
      { x: 165, y: 540, w: 55, h: 90 },
      { x: 965, y: 280, w: 55, h: 110 },
    ],
    features: {
      hangars: [
        { x: 178, y: 152, w: 178, h: 104 },
        { x: 744, y: 118, w: 188, h: 116 },
      ],
      tents: [
        { x: 500, y: 500, w: 135, h: 75 },
        { x: 878, y: 468, w: 145, h: 80 },
      ],
      crates: [
        { x: 325, y: 455 },
        { x: 380, y: 462 },
        { x: 710, y: 456 },
        { x: 770, y: 462 },
        { x: 584, y: 576 },
      ],
      barriers: [
        { x: 246, y: 362, w: 230, h: 28 },
        { x: 650, y: 358, w: 250, h: 28 },
      ],
      towers: [
        { x: 150, y: 560 },
        { x: 1000, y: 315 },
      ],
    },
  },
  rooftops: {
    name: "City Rooftops",
    colors: { sky: "#5f7780", horizon: "#b4b8ad", floor: "#4d5452", farFloor: "#202628", wall: [170, 176, 165] },
    walls: [
      { x: 70, y: 70, w: 420, h: 30 },
      { x: 70, y: 680, w: 420, h: 30 },
      { x: 70, y: 70, w: 30, h: 640 },
      { x: 460, y: 70, w: 30, h: 250 },
      { x: 460, y: 460, w: 30, h: 250 },
      { x: 710, y: 70, w: 420, h: 30 },
      { x: 710, y: 680, w: 420, h: 30 },
      { x: 710, y: 70, w: 30, h: 250 },
      { x: 710, y: 460, w: 30, h: 250 },
      { x: 1100, y: 70, w: 30, h: 640 },
      { x: 515, y: 330, w: 170, h: 24 },
      { x: 515, y: 426, w: 170, h: 24 },
      { x: 250, y: 210, w: 90, h: 34 },
      { x: 865, y: 540, w: 105, h: 34 },
      { x: 205, y: 515, w: 56, h: 56 },
      { x: 900, y: 185, w: 56, h: 56 },
    ],
    features: {
      roofs: [
        { x: 100, y: 100, w: 360, h: 580 },
        { x: 740, y: 100, w: 360, h: 580 },
      ],
      bridge: { x: 490, y: 354, w: 220, h: 72 },
      pools: [
        { x: 160, y: 170, w: 86, h: 48 },
        { x: 970, y: 565, w: 78, h: 46 },
      ],
      gardens: [
        { x: 290, y: 525, w: 96, h: 92 },
        { x: 790, y: 140, w: 92, h: 88 },
      ],
      vents: [
        { x: 275, y: 222 },
        { x: 910, y: 558 },
        { x: 226, y: 542 },
        { x: 928, y: 210 },
      ],
    },
  },
  forest: {
    name: "Forest Training Arena",
    colors: { sky: "#7fb7a3", horizon: "#5f8f68", floor: "#29502e", farFloor: "#0d1d12", wall: [82, 64, 43] },
    walls: [
      { x: 80, y: 80, w: 1040, h: 34 },
      { x: 80, y: 666, w: 1040, h: 34 },
      { x: 80, y: 80, w: 34, h: 620 },
      { x: 1086, y: 80, w: 34, h: 620 },
      { x: 515, y: 185, w: 170, h: 170 },
      { x: 455, y: 355, w: 300, h: 32 },
      { x: 548, y: 388, w: 42, h: 210 },
      { x: 245, y: 170, w: 54, h: 210 },
      { x: 875, y: 150, w: 54, h: 250 },
      { x: 210, y: 565, w: 220, h: 42 },
      { x: 800, y: 555, w: 225, h: 42 },
    ],
    features: {
      treehouse: { x: 500, y: 155, w: 220, h: 205 },
      deck: { x: 455, y: 350, w: 300, h: 42 },
      stairs: { x: 545, y: 390, w: 90, h: 210 },
      stream: { x: 120, y: 610, w: 960, h: 54 },
      trunks: [
        { x: 270, y: 170 },
        { x: 905, y: 160 },
        { x: 580, y: 420 },
        { x: 180, y: 505 },
        { x: 1015, y: 505 },
      ],
      ferns: [
        { x: 170, y: 575 },
        { x: 365, y: 560 },
        { x: 795, y: 575 },
        { x: 1005, y: 548 },
        { x: 340, y: 245 },
      ],
      vines: [
        { x: 430, y: 210 },
        { x: 760, y: 225 },
        { x: 650, y: 135 },
      ],
    },
  },
  island: {
    name: "Island Drop",
    colors: { sky: "#8cc9df", horizon: "#c8dfcc", floor: "#4f8a4f", farFloor: "#1e4d36", wall: [98, 86, 64] },
    width: 3200,
    height: 3200,
    walls: [
      { x: 815, y: 730, w: 260, h: 34 },
      { x: 815, y: 980, w: 95, h: 34 },
      { x: 985, y: 980, w: 90, h: 34 },
      { x: 815, y: 730, w: 34, h: 284 },
      { x: 1041, y: 730, w: 34, h: 284 },
      { x: 1420, y: 620, w: 310, h: 34 },
      { x: 1420, y: 910, w: 105, h: 34 },
      { x: 1605, y: 910, w: 125, h: 34 },
      { x: 1420, y: 620, w: 34, h: 324 },
      { x: 1696, y: 620, w: 34, h: 324 },
      { x: 2050, y: 850, w: 310, h: 34 },
      { x: 2050, y: 1140, w: 110, h: 34 },
      { x: 2245, y: 1140, w: 115, h: 34 },
      { x: 2050, y: 850, w: 34, h: 324 },
      { x: 2326, y: 850, w: 34, h: 324 },
      { x: 685, y: 1830, w: 300, h: 34 },
      { x: 685, y: 2110, w: 105, h: 34 },
      { x: 870, y: 2110, w: 115, h: 34 },
      { x: 685, y: 1830, w: 34, h: 314 },
      { x: 951, y: 1830, w: 34, h: 314 },
      { x: 1510, y: 1880, w: 365, h: 34 },
      { x: 1510, y: 2225, w: 135, h: 34 },
      { x: 1735, y: 2225, w: 140, h: 34 },
      { x: 1510, y: 1880, w: 34, h: 379 },
      { x: 1841, y: 1880, w: 34, h: 379 },
      { x: 2320, y: 1780, w: 330, h: 34 },
      { x: 2320, y: 2090, w: 120, h: 34 },
      { x: 2525, y: 2090, w: 125, h: 34 },
      { x: 2320, y: 1780, w: 34, h: 344 },
      { x: 2616, y: 1780, w: 34, h: 344 },
      { x: 1280, y: 1370, w: 640, h: 34 },
      { x: 1280, y: 1580, w: 250, h: 34 },
      { x: 1655, y: 1580, w: 265, h: 34 },
      { x: 1280, y: 1370, w: 34, h: 244 },
      { x: 1886, y: 1370, w: 34, h: 244 },
    ],
    features: {
      shore: { x: 1600, y: 1600, radius: 1480 },
      water: { x: 1600, y: 1600, radius: 1570 },
      huts: [
        { x: 815, y: 730, w: 260, h: 284, name: "Beach House" },
        { x: 1420, y: 620, w: 310, h: 324, name: "Harbor House" },
        { x: 2050, y: 850, w: 310, h: 324, name: "Hill House" },
        { x: 685, y: 1830, w: 300, h: 314, name: "West House" },
        { x: 1510, y: 1880, w: 365, h: 379, name: "Hotel" },
        { x: 2320, y: 1780, w: 330, h: 344, name: "East House" },
        { x: 1280, y: 1370, w: 640, h: 244, name: "Market" },
      ],
      floors: [
        { x: 900, y: 815 }, { x: 1560, y: 755 }, { x: 2190, y: 1000 },
        { x: 820, y: 1980 }, { x: 1680, y: 2050 }, { x: 2470, y: 1940 },
        { x: 1600, y: 1490 },
      ],
      palms: [
        { x: 410, y: 550 }, { x: 700, y: 420 }, { x: 1090, y: 360 },
        { x: 1960, y: 390 }, { x: 2540, y: 520 }, { x: 2840, y: 900 },
        { x: 420, y: 2500 }, { x: 770, y: 2740 }, { x: 1320, y: 2820 },
        { x: 2060, y: 2790 }, { x: 2650, y: 2520 }, { x: 2920, y: 1840 },
        { x: 620, y: 1420 }, { x: 2740, y: 1370 },
      ],
      rocks: [
        { x: 520, y: 920 }, { x: 1120, y: 650 }, { x: 2420, y: 690 },
        { x: 420, y: 1710 }, { x: 1080, y: 2340 }, { x: 2290, y: 2430 },
        { x: 2870, y: 1530 },
      ],
      lagoons: [
        { x: 1390, y: 930, w: 360, h: 180 },
        { x: 2070, y: 1390, w: 430, h: 210 },
      ],
    },
  },
  fort: {
    name: "Void Castle Field",
    colors: { sky: "#9dc8df", horizon: "#6f765c", floor: "#4f8544", farFloor: "#22351f", wall: [128, 122, 106] },
    walls: [
      { x: 110, y: 96, w: 390, h: 36, kind: "moat" },
      { x: 700, y: 96, w: 390, h: 36, kind: "moat" },
      { x: 110, y: 668, w: 980, h: 36, kind: "moat" },
      { x: 110, y: 96, w: 36, h: 608, kind: "moat" },
      { x: 1054, y: 96, w: 36, h: 608, kind: "moat" },
      { x: 190, y: 168, w: 315, h: 48 },
      { x: 695, y: 168, w: 315, h: 48 },
      { x: 190, y: 584, w: 315, h: 48 },
      { x: 695, y: 584, w: 315, h: 48 },
      { x: 190, y: 168, w: 48, h: 172 },
      { x: 190, y: 460, w: 48, h: 172 },
      { x: 962, y: 168, w: 48, h: 172 },
      { x: 962, y: 460, w: 48, h: 172 },
      { x: 150, y: 128, w: 126, h: 126 },
      { x: 924, y: 128, w: 126, h: 126 },
      { x: 150, y: 546, w: 126, h: 126 },
      { x: 924, y: 546, w: 126, h: 126 },
      { x: 505, y: 584, w: 190, h: 48 },
      { x: 190, y: 340, w: 48, h: 120 },
      { x: 962, y: 340, w: 48, h: 120 },
    ],
    features: {
      courtyard: { x: 238, y: 216, w: 724, h: 368 },
      void: { x: 408, y: 322, w: 384, h: 156 },
      gate: { x: 505, y: 154, w: 190, h: 82 },
      moat: [
        { x: 110, y: 96, w: 390, h: 36 },
        { x: 700, y: 96, w: 390, h: 36 },
        { x: 110, y: 668, w: 980, h: 36 },
        { x: 110, y: 96, w: 36, h: 608 },
        { x: 1054, y: 96, w: 36, h: 608 },
      ],
      towers: [
        { x: 213, y: 191 },
        { x: 987, y: 191 },
        { x: 213, y: 609 },
        { x: 987, y: 609 },
      ],
      crates: [
        { x: 300, y: 278 },
        { x: 900, y: 522 },
      ],
      stairs: [
        { x: 315, y: 230, w: 92, h: 132 },
        { x: 793, y: 230, w: 92, h: 132 },
        { x: 315, y: 438, w: 92, h: 132 },
        { x: 793, y: 438, w: 92, h: 132 },
      ],
      battlements: [
        { x: 238, y: 216, w: 724, h: 42 },
        { x: 238, y: 542, w: 724, h: 42 },
        { x: 238, y: 258, w: 42, h: 284 },
        { x: 920, y: 258, w: 42, h: 284 },
      ],
      dirt: [
        { x: 112, y: 116, w: 240, h: 70 },
        { x: 848, y: 116, w: 240, h: 70 },
        { x: 118, y: 636, w: 300, h: 44 },
        { x: 782, y: 636, w: 300, h: 44 },
      ],
      trenches: [
        { x: 330, y: 34, w: 190, h: 26 },
        { x: 680, y: 34, w: 190, h: 26 },
        { x: 246, y: 742, w: 708, h: 30 },
        { x: 42, y: 260, w: 28, h: 250 },
        { x: 1130, y: 260, w: 28, h: 250 },
      ],
      traps: [
        { x: 442, y: 76, radius: 42 },
        { x: 758, y: 76, radius: 42 },
        { x: 600, y: 728, radius: 46 },
        { x: 82, y: 380, radius: 42 },
        { x: 1118, y: 380, radius: 42 },
      ],
      flags: [{ x: 600, y: 176 }],
    },
  },
};

const FORT_FIELD = { width: 3000, height: 2400, dx: 900, dy: 800 };
maps.fort.width = FORT_FIELD.width;
maps.fort.height = FORT_FIELD.height;
shiftFortLayout(FORT_FIELD.dx, FORT_FIELD.dy);

function createRoomState(mapId) {
  const map = maps[mapId];
  return {
    players: new Map(),
    monsters: [],
    tanks: [],
    machineGuns: [],
    shots: [],
    placedC4: [],
    tripwires: [],
    traps: [],
    safetyCircle: null,
    islandDropUntil: 0,
    supplyDrops: [],
    nextSupplyDropAt: 0,
    bulletHoles: [],
    explosions: [],
    pickups: [],
    smoke: [],
    buildBlocks: [],
    map: mapId,
    walls: map.walls,
    width: map.width || 1200,
    height: map.height || 780,
    nextPickup: 0,
    gameStarted: false,
    buildPhaseEndsAt: 0,
    gateClosedUntil: 0,
    fortWinAt: 0,
    lastSurvivorAwarded: false,
    roundId: 0,
    roundHumanParticipants: 0,
    roundResult: null,
    aiEnabled: false,
    initialized: false,
  };
}

const rooms = new Map(Object.keys(maps).map((mapId) => [mapId, createRoomState(mapId)]));
let state = rooms.get("warehouse");

function shiftFortLayout(dx, dy) {
  const map = maps.fort;
  const shiftRect = (r) => {
    r.x += dx;
    r.y += dy;
  };
  const shiftPoint = (p) => {
    p.x += dx;
    p.y += dy;
  };
  map.walls.forEach(shiftRect);
  for (const key of ["courtyard", "void", "gate"]) if (map.features[key]) shiftRect(map.features[key]);
  for (const key of ["moat", "stairs", "battlements", "dirt", "trenches"]) for (const item of map.features[key] || []) shiftRect(item);
  for (const key of ["towers", "crates", "flags"]) for (const item of map.features[key] || []) shiftPoint(item);
  for (const item of map.features.traps || []) shiftPoint(item);
}

const sockets = new Map();
const botNames = [
  "Rook AI", "Ghost AI", "Vega AI", "Brick AI", "Nova AI",
  "Echo AI", "Sable AI", "Rift AI", "Juno AI", "Bolt AI",
  "Ash AI", "Onyx AI", "Flint AI", "Iris AI", "Knox AI",
  "Mica AI", "Quill AI", "Slate AI", "Voss AI", "Wren AI",
];
const MAX_RESPAWNS = 2;
const BUILD_PHASE_MS = 120000;
const START_BUILD_KIT = { cannon: 4, flame: 4, barricade: 8 };
const MONSTER_COUNT = 2000;
const BOT_COUNT = 20;
const ISLAND_DROP_MS = 20000;
const SAFETY_GRACE_MS = 5000;
const shopItems = {
  vest: { name: "Bulletproof Vest", price: 200, healthBonus: 20 },
  helmet: { name: "Helmet", price: 300, healthBonus: 20 },
  laser: { name: "Laser Gun", price: 400, weaponId: "laser" },
  grenadeLauncher: { name: "Grenade Launcher", price: 500, weaponId: "grenadeLauncher" },
  autoGrenadeLauncher: { name: "Auto Grenade Launcher", price: 600, weaponId: "autoGrenadeLauncher" },
  c4: { name: "C4 Explosive", price: 700, weaponId: "c4" },
  shotgun: { name: "Shotgun", price: 800, weaponId: "shotgun" },
  shield: { name: "Shield", price: 900, healthBonus: 10 },
  guidedMissile: { name: "Guided Missile", price: 1000, weaponId: "guidedMissile" },
  tripwireGun: { name: "Laser Tripwire", price: 112800, weaponId: "tripwireGun" },
};

function localAddresses() {
  const nets = os.networkInterfaces();
  const out = [];
  for (const list of Object.values(nets)) {
    for (const net of list || []) {
      if (net.family === "IPv4" && !net.internal) out.push(`http://${net.address}:${PORT}`);
    }
  }
  return out;
}

function serve(req, res) {
  const reqPath = req.url === "/" ? "/index.html" : decodeURIComponent(req.url.split("?")[0]);
  const file = path.normalize(path.join(PUBLIC, reqPath));
  if (!file.startsWith(PUBLIC)) {
    res.writeHead(403);
    res.end("Forbidden");
    return;
  }
  fs.readFile(file, (err, data) => {
    if (err) {
      res.writeHead(404);
      res.end("Not found");
      return;
    }
    const headers = { "Content-Type": MIME[path.extname(file)] || "application/octet-stream" };
    headers["Cache-Control"] = reqPath === "/sw.js" ? "no-cache, no-store, must-revalidate" : "no-cache";
    res.writeHead(200, headers);
    res.end(data);
  });
}

const server = http.createServer(serve);

server.on("upgrade", (req, socket) => {
  if (req.headers.upgrade !== "websocket") return socket.destroy();
  const key = req.headers["sec-websocket-key"];
  const accept = crypto
    .createHash("sha1")
    .update(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11")
    .digest("base64");
  socket.write([
    "HTTP/1.1 101 Switching Protocols",
    "Upgrade: websocket",
    "Connection: Upgrade",
    `Sec-WebSocket-Accept: ${accept}`,
    "",
    "",
  ].join("\r\n"));

  const requestUrl = new URL(req.url || "/", "http://localhost");
  const clientId = requestUrl.searchParams.get("client");
  const profileId = requestUrl.searchParams.get("profile");
  const requestedMap = requestUrl.searchParams.get("map");
  const roomId = maps[requestedMap] ? requestedMap : "warehouse";
  if (clientId) {
    for (const existing of sockets.values()) {
      const sameClient = clientId && existing.clientId === clientId;
      if (sameClient) existing.destroy();
    }
  }
  const id = crypto.randomUUID();
  socket.clientId = clientId;
  socket.profileId = profileId;
  socket.roomId = roomId;
  sockets.set(id, socket);
  socket.setKeepAlive(true, 4000);
  socket.setTimeout(10000);
  activateRoom(roomId);
  initializeRoom();
  const joinedAsPlayer = humanPlayers().length < roomHumanCapacity();
  if (joinedAsPlayer) addPlayer(id, profileId);
  send(id, { type: "welcome", id, weapons, world: publicWorld() });
  broadcast({ type: "toast", message: joinedAsPlayer ? "A duelist joined" : "A spectator joined" });

  socket.on("data", (buf) => {
    activateSocketRoom(id);
    readFrames(id, buf);
  });
  socket.on("timeout", () => socket.destroy());
  socket.on("close", () => {
    activateSocketRoom(id);
    removePlayer(id);
  });
  socket.on("error", () => {
    activateSocketRoom(id);
    removePlayer(id);
  });
});

function activateRoom(roomId) {
  state = rooms.get(roomId) || rooms.get("warehouse");
}

function activateSocketRoom(id) {
  activateRoom(sockets.get(id)?.roomId || "warehouse");
}

function initializeRoom() {
  if (state.initialized) return;
  state.initialized = true;
  resetMonsters();
}

function roomHumanCapacity() {
  return state.map === "island" || state.map === "fort" ? 20 : 2;
}

function setAiEnabled(enabled) {
  state.aiEnabled = Boolean(enabled);
  if (state.aiEnabled) {
    for (let i = 0; i < BOT_COUNT; i++) addBot(i);
  } else {
    const botIds = new Set([...state.players.values()].filter((p) => p.bot).map((p) => p.id));
    for (const tank of state.tanks) if (botIds.has(tank.driver)) tank.driver = null;
    for (const gun of state.machineGuns) if (botIds.has(gun.gunner)) gun.gunner = null;
    for (const id of botIds) state.players.delete(id);
    state.shots = state.shots.filter((shot) => !botIds.has(shot.owner));
  }
  broadcast({ type: "toast", message: state.aiEnabled ? "20 AI players joined this map" : "AI players removed from this map" });
}

function addPlayer(id, profileId) {
  const count = humanPlayers().length;
  const saved = recordFor(profileId);
  const player = {
    id,
    name: saved?.name && saved.name !== "Player" ? saved.name : `Player ${count + 1}`,
    x: count % 2 ? 1030 : 160,
    y: count % 2 ? 610 : 160,
    angle: count % 2 ? Math.PI : 0,
    color: count % 2 ? "#ffcb4d" : "#45d3ff",
    hp: 100,
    maxHp: 100,
    score: saved?.points || 0,
    weapon: weapons[count % 2 ? 1 : 0].id,
    ammo: 999,
    lastShot: 0,
    input: { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 },
    aliveAt: 0,
    respawnsLeft: MAX_RESPAWNS,
    eliminated: false,
    buildKit: { ...START_BUILD_KIT },
    tankId: null,
    machineGunId: null,
    inventory: [...(saved?.inventory || [])],
    foundWeapons: [],
    parachuting: false,
    altitude: 0,
    outsideCircleAt: 0,
    floor: 1,
    c4Used: false,
    bot: false,
    profileId,
    record: {
      playerKills: saved?.playerKills || 0,
      monsterKills: saved?.monsterKills || 0,
      wins: saved?.wins || 0,
      gamesPlayed: saved?.gamesPlayed || 0,
    },
  };
  state.players.set(id, player);
  placePlayerForMap(player, count);
  if (saved) {
    saved.gamesPlayed = (saved.gamesPlayed || 0) + 1;
    syncPlayerRecord(player);
  }
  if (!state.gameStarted) startRound();
  state.roundHumanParticipants = Math.max(state.roundHumanParticipants, humanPlayers().length);
}

function addBot(index) {
  const id = `bot-${index + 1}`;
  if (state.players.has(id)) return;
  const spawn = botSpawn(index);
  state.players.set(id, {
    id,
    name: botNames[index] || `AI ${index + 1}`,
    x: spawn.x,
    y: spawn.y,
    angle: spawn.angle,
    color: spawn.color,
    hp: 100,
    maxHp: 100,
    score: 0,
    weapon: weapons[index % 2 ? 3 : 1].id,
    ammo: 999,
    lastShot: 0,
    input: { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 },
    aliveAt: 0,
    respawnsLeft: MAX_RESPAWNS,
    eliminated: false,
    buildKit: { ...START_BUILD_KIT },
    tankId: null,
    machineGunId: null,
    inventory: [],
    foundWeapons: [],
    parachuting: false,
    altitude: 0,
    outsideCircleAt: 0,
    floor: 1,
    c4Used: false,
    bot: true,
    brain: {
      nextThink: 0,
      strafe: Math.random() < 0.5 ? -1 : 1,
      wander: Math.random() * Math.PI * 2,
    },
  });
}

function botSpawn(index) {
  const columns = 10;
  const side = index % 2;
  const row = Math.floor(index / 2);
  return {
    x: side ? 980 - (row % columns) * 42 : 220 + (row % columns) * 42,
    y: side ? 580 - Math.floor(row / columns) * 58 : 260 + Math.floor(row / columns) * 58,
    angle: side ? Math.PI : 0,
    color: side ? "#ff6a3d" : "#a6ff63",
  };
}

function removePlayer(id) {
  sockets.delete(id);
  const player = state.players.get(id);
  if (player && !player.bot) {
    const tank = state.tanks.find((t) => t.driver === id);
    if (tank) tank.driver = null;
    const gun = state.machineGuns.find((g) => g.gunner === id);
    if (gun) gun.gunner = null;
    state.players.delete(id);
    broadcast({ type: "toast", message: "A player left" });
    checkLastSurvivor();
  }
}

function humanPlayers() {
  return [...state.players.values()].filter((p) => !p.bot);
}

function currentGameMode() {
  if (state.map === "fort") return "fort-defense";
  if (state.map === "island") return "island-survival";
  return "duel";
}

function readFrames(id, chunk) {
  const socket = sockets.get(id);
  if (!socket) return;
  const buffer = socket.frameBuffer?.length
    ? Buffer.concat([socket.frameBuffer, chunk])
    : chunk;
  let offset = 0;
  while (buffer.length - offset >= 2) {
    const frameStart = offset;
    const byte1 = buffer[offset++];
    const byte2 = buffer[offset++];
    const masked = byte2 & 128;
    let len = byte2 & 127;
    if (len === 126) {
      if (buffer.length - offset < 2) {
        offset = frameStart;
        break;
      }
      len = buffer.readUInt16BE(offset);
      offset += 2;
    } else if (len === 127) {
      if (buffer.length - offset < 8) {
        offset = frameStart;
        break;
      }
      len = Number(buffer.readBigUInt64BE(offset));
      offset += 8;
    }
    if (masked && buffer.length - offset < 4) {
      offset = frameStart;
      break;
    }
    const mask = masked ? buffer.slice(offset, offset + 4) : null;
    if (masked) offset += 4;
    if (buffer.length - offset < len) {
      offset = frameStart;
      break;
    }
    const payload = buffer.slice(offset, offset + len);
    offset += len;
    const opcode = byte1 & 15;
    if (opcode === 8) {
      socket.frameBuffer = Buffer.alloc(0);
      return socket.end();
    }
    const msg = Buffer.alloc(payload.length);
    for (let i = 0; i < payload.length; i++) msg[i] = mask ? payload[i] ^ mask[i % 4] : payload[i];
    if (opcode === 9) {
      socket.write(Buffer.concat([Buffer.from([138, msg.length]), msg]));
      continue;
    }
    if (opcode !== 1) continue;
    try {
      handle(id, JSON.parse(msg.toString("utf8")));
    } catch {}
  }
  socket.frameBuffer = offset < buffer.length ? buffer.subarray(offset) : Buffer.alloc(0);
}

function frame(data) {
  const payload = Buffer.from(JSON.stringify(data));
  if (payload.length < 126) return Buffer.concat([Buffer.from([129, payload.length]), payload]);
  if (payload.length <= 65535) {
    const header = Buffer.alloc(4);
    header[0] = 129;
    header[1] = 126;
    header.writeUInt16BE(payload.length, 2);
    return Buffer.concat([header, payload]);
  }
  const header = Buffer.alloc(10);
  header[0] = 129;
  header[1] = 127;
  header.writeBigUInt64BE(BigInt(payload.length), 2);
  return Buffer.concat([header, payload]);
}

function send(id, data) {
  const socket = sockets.get(id);
  if (socket && !socket.destroyed) socket.write(frame(data));
}

function broadcast(data) {
  const packet = frame(data);
  for (const socket of sockets.values()) {
    if (!socket.destroyed && socket.roomId === state.map) socket.write(packet);
  }
}

function handle(id, msg) {
  const player = state.players.get(id);
  if (!player) return;
  if (msg.type === "input") {
    const requestedViewAngle = Number(msg.viewAngle);
    const hasViewAngle = Number.isFinite(requestedViewAngle);
    if (hasViewAngle) {
      player.angle = Math.atan2(Math.sin(requestedViewAngle), Math.cos(requestedViewAngle));
    }
    player.input = {
      x: clamp(Number(msg.x) || 0, -1, 1),
      y: clamp(Number(msg.y) || 0, -1, 1),
      turn: clamp(Number(msg.turn) || 0, -1, 1),
      fire: Boolean(msg.fire),
      aim: Boolean(msg.aim),
      aimAngle: clamp(Number(msg.aimAngle) || 0, -0.55, 0.55),
      absoluteLook: hasViewAngle,
    };
  }
  if (msg.type === "name") {
    player.name = String(msg.name || "Player").slice(0, 16);
    syncPlayerRecord(player);
  }
  if (msg.type === "map" && maps[msg.map]) {
    send(player.id, { type: "toast", message: "Reconnecting to the selected map" });
  }
  if (msg.type === "weapon" && hasWeapon(msg.weapon)) {
    if (canUseWeapon(player, msg.weapon)) {
      player.weapon = msg.weapon;
      send(player.id, { type: "weaponSelected", weapon: msg.weapon });
    } else {
      send(player.id, { type: "weaponRejected", weapon: msg.weapon });
      send(player.id, { type: "toast", message: weaponAccessMessage(player, msg.weapon) });
    }
  }
  if (msg.type === "tank") toggleTank(player);
  if (msg.type === "machineGun") toggleMachineGun(player);
  if (msg.type === "buy") buyShopItem(player, msg.item);
  if (msg.type === "ai") setAiEnabled(msg.enabled);
  if (msg.type === "build" && state.map === "fort") send(player.id, { type: "toast", message: "Castle defenses are already built" });
  if (msg.type === "build" && state.map === "island") toggleIslandFloor(player);
}

function clamp(n, a, b) {
  return Math.max(a, Math.min(b, n));
}

function inBuildPhase(now = Date.now()) {
  return state.gameStarted && now < state.buildPhaseEndsAt;
}

function tick() {
  const now = Date.now();
  const building = inBuildPhase(now);
  if (state.map === "fort" && state.gameStarted && state.fortWinAt && now >= state.fortWinAt) {
    state.gameStarted = false;
    state.gateClosedUntil = 0;
    state.fortWinAt = 0;
    state.roundResult = { type: "fort-held" };
    state.shots = [];
    for (const player of humanPlayers()) {
      if (!player.profileId || player.eliminated) continue;
      const record = recordFor(player.profileId);
      record.wins = (record.wins || 0) + 1;
      syncPlayerRecord(player);
    }
    broadcast({ type: "toast", message: "Players win. The fort held for 1 minute." });
  }
  if (state.gameStarted) {
    updateBots(now);
    if (state.map === "fort") updateMonsters(now, building);
    if (state.map === "fort" && !building) updateTraps(now);
    if (state.map === "island") updateIslandCircle(now);
    if (state.map === "island") updateSupplyDrops(now);
    if (!building) updateDefenses(now);
    updateTripwires(now);
  }
  updateTanks(now, building);
  updateMachineGuns(now, building);
  updatePlacedC4(now);
  for (const p of state.players.values()) {
    if (p.eliminated) continue;
    if (p.tankId) continue;
    if (p.machineGunId) continue;
    if (p.hp <= 0) {
      if (now > p.aliveAt) respawn(p);
      continue;
    }
    p.parachuting = state.map === "island" && now < state.islandDropUntil;
    p.altitude = p.parachuting ? Math.ceil(((state.islandDropUntil - now) / ISLAND_DROP_MS) * 1200) : 0;
    const scopedLongshot = p.weapon === "longshot" && p.input.aim && !p.parachuting;
    if (!p.input.absoluteLook) {
      p.angle += p.input.turn * (p.parachuting ? 0.082 : scopedLongshot ? 0.022 : 0.065);
    }
    const moveInputScale = p.parachuting ? 0.46 : 0.32;
    const moveX = clamp(p.input.x, -1, 1) * moveInputScale;
    const moveY = clamp(p.input.y, -1, 1) * moveInputScale;
    const forwardX = Math.cos(p.angle) * moveY;
    const forwardY = Math.sin(p.angle) * moveY;
    const strafeX = Math.cos(p.angle + Math.PI / 2) * moveX;
    const strafeY = Math.sin(p.angle + Math.PI / 2) * moveX;
    const len = Math.hypot(forwardX + strafeX, forwardY + strafeY) || 1;
    const moveSpeed = p.parachuting ? 6.7 : scopedLongshot ? 0.78 : 1.72;
    movePlayer(p, ((forwardX + strafeX) / len) * moveSpeed, ((forwardY + strafeY) / len) * moveSpeed, p.parachuting);
    if (p.input.fire && state.gameStarted && !building) shoot(p, now);
    if (p.parachuting) continue;
    for (let i = state.pickups.length - 1; i >= 0; i--) {
      const item = state.pickups[i];
      if (Math.hypot(p.x - item.x, p.y - item.y) < 34) {
        if (item.gear) {
          applyGear(p, item.gear);
        } else {
          p.weapon = item.weapon;
          p.foundWeapons ||= [];
          if (!p.foundWeapons.includes(item.weapon)) p.foundWeapons.push(item.weapon);
        }
        state.pickups.splice(i, 1);
        send(p.id, { type: "toast", message: item.gear ? `Picked up ${shopItems[item.gear]?.name || "gear"}` : `Picked up ${weapon(item.weapon).name}` });
      }
    }
  }

  for (let i = state.shots.length - 1; i >= 0; i--) {
    const s = state.shots[i];
    if (s.guided) updateGuidedShot(s);
    s.x += s.vx;
    s.y += s.vy;
    s.life--;
    const wall = state.walls.find((w) => rectHit(s.x, s.y, w));
    const hitWall = s.x < 0 || s.y < 0 || s.x > state.width || s.y > state.height || wall;
    if (hitWall || s.life <= 0) {
      if (wall && !s.smoke) addBulletHole(s.x, s.y);
      if (s.explosive || s.smoke) boom(s, s.smoke);
      state.shots.splice(i, 1);
      continue;
    }
    for (const monster of state.monsters) {
      if (s.owner === monster.id) continue;
      if (monster.hp > 0 && Math.hypot(monster.x - s.x, monster.y - s.y) < monster.radius) {
        const wasAlive = monster.hp > 0;
        monster.hp -= s.oneShot ? monster.maxHp : s.tankShell ? monster.maxHp : s.damage;
        monster.hitAt = now;
        if (s.explosive) boom(s, false);
        if (monster.hp <= 0) {
          monster.hp = 0;
          monster.aliveAt = now + 3500;
          if (wasAlive && !s.tankShell) awardPoints(s.owner, 200);
        }
        state.shots.splice(i, 1);
        break;
      }
    }
    if (!state.shots.includes(s)) continue;
    for (const p of state.players.values()) {
      if (!playerDamageAllowed(s.owner) || p.tankId) continue;
      if (p.id !== s.owner && !p.eliminated && p.hp > 0 && Math.hypot(p.x - s.x, p.y - s.y) < 22) {
        p.hp -= s.oneShot ? p.maxHp || 999 : s.damage;
        if (s.explosive) boom(s, false);
        if (p.hp <= 0) {
          p.hp = 0;
          p.aliveAt = Date.now() + 1800;
          if (p.respawnsLeft <= 0) {
            p.eliminated = true;
            p.aliveAt = 0;
            p.input = { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 };
            broadcast({ type: "toast", message: `${p.name} is out of respawns` });
            checkLastSurvivor();
          }
          awardPoints(s.owner, 100);
        }
        state.shots.splice(i, 1);
        break;
      }
    }
    if (!state.shots.includes(s)) continue;
    for (const tank of state.tanks) {
      if (!s.explosive || s.tankShell) continue;
      if (tank.hp > 0 && Math.hypot(tank.x - s.x, tank.y - s.y) < 44) {
        tank.hp = Math.max(0, tank.hp - Math.round(s.damage * 0.45));
        if (tank.hp <= 0 && tank.driver) {
          const driver = state.players.get(tank.driver);
          if (driver) driver.tankId = null;
          tank.driver = null;
          state.explosions.push({ x: tank.x, y: tank.y, created: now, radius: 130 });
        }
        state.shots.splice(i, 1);
        break;
      }
    }
    if (!state.shots.includes(s)) continue;
    for (const gun of state.machineGuns) {
      if (gun.hp > 0 && Math.hypot(gun.x - s.x, gun.y - s.y) < 32) {
        gun.hp = Math.max(0, gun.hp - Math.round(s.damage * 0.6));
        if (gun.hp <= 0 && gun.gunner) {
          const gunner = state.players.get(gun.gunner);
          if (gunner) gunner.machineGunId = null;
          gun.gunner = null;
          state.explosions.push({ x: gun.x, y: gun.y, created: now, radius: 82 });
        }
        state.shots.splice(i, 1);
        break;
      }
    }
  }

  state.smoke = state.smoke.filter((s) => now - s.created < (s.supply ? 18000 : 5200));
  state.explosions = state.explosions.filter((e) => now - e.created < 650);
  if (state.map !== "fort" && state.map !== "island" && now > state.nextPickup && state.pickups.length < 6) {
    spawnPickup();
    state.nextPickup = now + 2600;
  }
  broadcast({ type: "state", world: publicWorld() });
}

function weapon(id) {
  return weapons.find((w) => w.id === id) || weapons[0];
}

function playerDamageAllowed(ownerId) {
  const ownerIsPlayer = state.players.has(ownerId) || ownerId === "fort";
  return !(ownerIsPlayer && state.map === "fort");
}

function hasWeapon(id) {
  return weapons.some((w) => w.id === id);
}

function canUseWeapon(player, weaponId) {
  const selected = weapon(weaponId);
  if (state.map === "island") return Boolean(player.foundWeapons?.includes(weaponId));
  return !selected.shopItem || player.inventory?.includes(selected.shopItem);
}

function weaponAccessMessage(player, weaponId) {
  const selected = weapon(weaponId);
  if (state.map === "island" && !player.foundWeapons?.includes(weaponId)) return `Find ${selected.name} on the island first`;
  return `Buy ${selected.name} in the shop first`;
}

function islandCenter() {
  return { x: state.width / 2, y: state.height / 2 };
}

function resetIslandCircle(now = Date.now()) {
  if (state.map !== "island") {
    state.safetyCircle = null;
    state.islandDropUntil = 0;
    return;
  }
  const c = islandCenter();
  state.safetyCircle = {
    x: c.x,
    y: c.y,
    radius: 1480,
    nextShrinkAt: now + 10000,
    step: 0,
  };
  state.islandDropUntil = now + ISLAND_DROP_MS;
}

function updateIslandCircle(now) {
  if (!state.safetyCircle) resetIslandCircle(now);
  const livingHumans = [...state.players.values()].filter((p) => !p.bot && !p.eliminated && p.hp > 0);
  if (state.gameStarted && livingHumans.length <= 1) return;
  while (state.safetyCircle && now >= state.safetyCircle.nextShrinkAt) {
    state.safetyCircle.step++;
    state.safetyCircle.radius = Math.max(120, 1480 - state.safetyCircle.step * 150);
    state.safetyCircle.nextShrinkAt += 10000;
    broadcast({ type: "toast", message: `Safety circle shrinking: ${Math.round(state.safetyCircle.radius)}` });
  }
  if (!state.safetyCircle || now < state.islandDropUntil) return;
  for (const p of state.players.values()) {
    if (p.eliminated || p.hp <= 0) continue;
    const d = Math.hypot(p.x - state.safetyCircle.x, p.y - state.safetyCircle.y);
    if (d > state.safetyCircle.radius) {
      p.outsideCircleAt ||= now;
      if (now - p.outsideCircleAt < SAFETY_GRACE_MS) continue;
      p.hp = 0;
      p.eliminated = true;
      p.aliveAt = 0;
      p.input = { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 };
      broadcast({ type: "toast", message: `${p.name} was outside the safety circle` });
      checkLastSurvivor();
    } else {
      p.outsideCircleAt = 0;
    }
  }
}

function updateSupplyDrops(now) {
  if (!state.nextSupplyDropAt || now < state.nextSupplyDropAt) return;
  state.nextSupplyDropAt = 0;
  const angle = Math.random() * Math.PI * 2;
  const dist = 250 + Math.random() * 850;
  const x = clamp(state.width / 2 + Math.cos(angle) * dist, 360, state.width - 360);
  const y = clamp(state.height / 2 + Math.sin(angle) * dist, 360, state.height - 360);
  state.supplyDrops.push({ id: crypto.randomUUID(), x, y, landedAt: now, color: "#b32626" });
  state.smoke.push({ x, y, created: now, supply: true });
  [
    { weapon: "longshot" },
    { weapon: "grenadeLauncher" },
    { gear: "vest" },
    { gear: "helmet" },
    { gear: "shield" },
  ].forEach((item, index, list) => {
    const a = (Math.PI * 2 * index) / list.length;
    state.pickups.push({
      x: x + Math.cos(a) * 54,
      y: y + Math.sin(a) * 54,
      ...item,
    });
  });
  broadcast({ type: "toast", message: "Red supply box landed. Look for smoke." });
}

function movePlayer(p, dx, dy, airborne = false) {
  const old = { x: p.x, y: p.y };
  p.x = clamp(p.x + dx, 28, state.width - 28);
  if (!airborne && blocked(p)) p.x = old.x;
  p.y = clamp(p.y + dy, 28, state.height - 28);
  if (!airborne && blocked(p)) p.y = old.y;
}

function resetTanks() {
  for (const p of state.players.values()) p.tankId = null;
  if (state.map === "island") {
    state.tanks = [
      { id: "jeep-1", x: 1180, y: 1180, angle: 0, hp: 160, driver: null, lastShot: 0, color: "#35735f", vehicle: "jeep" },
      { id: "jeep-2", x: 2210, y: 1320, angle: Math.PI, hp: 160, driver: null, lastShot: 0, color: "#8d7c43", vehicle: "jeep" },
      { id: "buggy-1", x: 1040, y: 2420, angle: -Math.PI / 2, hp: 130, driver: null, lastShot: 0, color: "#b86f36", vehicle: "buggy" },
      { id: "truck-1", x: 2450, y: 2320, angle: Math.PI / 2, hp: 210, driver: null, lastShot: 0, color: "#4b6878", vehicle: "truck" },
    ];
    return;
  }
  if (state.map !== "fort") {
    state.tanks = [];
    return;
  }
  const { dx, dy } = FORT_FIELD;
  state.tanks = [
    { id: "tank-1", x: dx + 540, y: dy + 400, angle: -Math.PI / 2, hp: 260, driver: null, lastShot: 0, color: "#697b2f" },
    { id: "tank-2", x: dx + 660, y: dy + 400, angle: -Math.PI / 2, hp: 260, driver: null, lastShot: 0, color: "#7f873b" },
  ];
}

function resetMachineGuns() {
  for (const p of state.players.values()) p.machineGunId = null;
  const { dx, dy } = FORT_FIELD;
  state.machineGuns = [
    { id: "mg-north-1", x: dx + 345, y: dy + 226, angle: -Math.PI / 2, hp: 180, gunner: null, lastShot: 0 },
    { id: "mg-north-2", x: dx + 855, y: dy + 226, angle: -Math.PI / 2, hp: 180, gunner: null, lastShot: 0 },
    { id: "mg-west", x: dx + 250, y: dy + 410, angle: Math.PI, hp: 180, gunner: null, lastShot: 0 },
    { id: "mg-east", x: dx + 950, y: dy + 410, angle: 0, hp: 180, gunner: null, lastShot: 0 },
    { id: "mg-south-1", x: dx + 345, y: dy + 574, angle: Math.PI / 2, hp: 180, gunner: null, lastShot: 0 },
    { id: "mg-south-2", x: dx + 855, y: dy + 574, angle: Math.PI / 2, hp: 180, gunner: null, lastShot: 0 },
  ];
}

function resetFortDefenses() {
  state.buildBlocks = [];
  state.traps = [];
  if (state.map !== "fort") return;
  const { dx, dy } = FORT_FIELD;
  const defenses = [
    ["cannon", dx + 330, dy + 232],
    ["cannon", dx + 822, dy + 232],
    ["cannon", dx + 410, dy + 56],
    ["cannon", dx + 742, dy + 56],
    ["flame", dx + 250, dy + 350],
    ["flame", dx + 902, dy + 350],
    ["cannon", dx + 330, dy + 520],
    ["cannon", dx + 822, dy + 520],
    ["flame", dx + 250, dy + 470],
    ["flame", dx + 902, dy + 470],
  ];
  state.buildBlocks = defenses.map(([kind, x, y], index) => ({
    id: `fort-defense-${index}`,
    x,
    y,
    w: 48,
    h: 48,
    built: true,
    kind,
    owner: "fort",
    lastShot: 0,
  }));
  state.traps = (maps.fort.features.traps || []).map((trap, index) => ({
    id: `fort-trap-${index}`,
    x: trap.x,
    y: trap.y,
    radius: trap.radius || 42,
    active: true,
  }));
}

function toggleMachineGun(p) {
  if (!p || p.eliminated || p.hp <= 0 || state.map !== "fort") return;
  if (p.machineGunId) {
    const gun = state.machineGuns.find((g) => g.id === p.machineGunId);
    if (gun) {
      gun.gunner = null;
      p.x = gun.x + Math.cos(gun.angle + Math.PI) * 36;
      p.y = gun.y + Math.sin(gun.angle + Math.PI) * 36;
      p.angle = gun.angle;
    }
    p.machineGunId = null;
    send(p.id, { type: "toast", message: "Left heavy machine gun" });
    return;
  }
  if (p.tankId) toggleTank(p);
  const gun = state.machineGuns.find((g) => !g.gunner && g.hp > 0 && Math.hypot(g.x - p.x, g.y - p.y) < 86);
  if (!gun) {
    send(p.id, { type: "toast", message: "Move closer to a battlement gun" });
    return;
  }
  gun.gunner = p.id;
  p.machineGunId = gun.id;
  p.x = gun.x;
  p.y = gun.y;
  p.angle = gun.angle;
  send(p.id, { type: "toast", message: "Heavy machine gun mounted" });
}

function toggleTank(p) {
  if (!p || p.eliminated || p.hp <= 0 || (state.map !== "fort" && state.map !== "island")) return;
  if (p.machineGunId) toggleMachineGun(p);
  if (p.tankId) {
    const tank = state.tanks.find((t) => t.id === p.tankId);
    if (tank) {
      tank.driver = null;
      p.x = tank.x + Math.cos(tank.angle + Math.PI / 2) * 48;
      p.y = tank.y + Math.sin(tank.angle + Math.PI / 2) * 48;
      p.angle = tank.angle;
    }
    p.tankId = null;
    send(p.id, { type: "toast", message: state.map === "island" ? "Exited vehicle" : "Exited tank" });
    return;
  }
  const tank = state.tanks.find((t) => !t.driver && t.hp > 0 && Math.hypot(t.x - p.x, t.y - p.y) < 82);
  if (!tank) {
    send(p.id, { type: "toast", message: state.map === "island" ? "Move closer to a vehicle" : "Move closer to a tank" });
    return;
  }
  tank.driver = p.id;
  p.tankId = tank.id;
  p.x = tank.x;
  p.y = tank.y;
  p.angle = tank.angle;
  send(p.id, { type: "toast", message: state.map === "island" ? "Driving vehicle" : "Driving tank" });
}

function toggleIslandFloor(p) {
  if (!p || state.map !== "island" || p.eliminated || p.hp <= 0 || p.tankId) return;
  const stair = (maps.island.features.floors || []).find((spot) => Math.hypot(spot.x - p.x, spot.y - p.y) < 92);
  if (!stair) {
    send(p.id, { type: "toast", message: "Move closer to stairs" });
    return;
  }
  p.floor = p.floor === 2 ? 1 : 2;
  send(p.id, { type: "toast", message: p.floor === 2 ? "Went to second floor" : "Went to first floor" });
}

function updateMachineGuns(now, building) {
  for (const gun of state.machineGuns) {
    if (gun.hp <= 0 || !gun.gunner) continue;
    const p = state.players.get(gun.gunner);
    if (!p || p.eliminated || p.hp <= 0 || p.machineGunId !== gun.id) {
      gun.gunner = null;
      if (p) p.machineGunId = null;
      continue;
    }
    gun.angle += p.input.turn * 0.052;
    gun.angle += (p.input.aimAngle || 0) * 0.18;
    p.x = gun.x;
    p.y = gun.y;
    p.angle = gun.angle;
    if (p.input.fire && state.gameStarted && !building && now - gun.lastShot > 95) {
      gun.lastShot = now;
      const spread = (Math.random() - 0.5) * 0.035;
      const angle = gun.angle + spread;
      state.shots.push({
        owner: p.id,
        x: gun.x + Math.cos(angle) * 38,
        y: gun.y + Math.sin(angle) * 38,
        vx: Math.cos(angle) * 18,
        vy: Math.sin(angle) * 18,
        damage: 14,
        explosive: false,
        smoke: false,
        color: "#f0d27a",
        life: 72,
      });
    }
  }
}

function updateTanks(now, building) {
  for (const tank of state.tanks) {
    if (tank.hp <= 0 || !tank.driver) continue;
    const p = state.players.get(tank.driver);
    if (!p || p.eliminated || p.hp <= 0 || p.tankId !== tank.id) {
      tank.driver = null;
      if (p) p.tankId = null;
      continue;
    }
    tank.angle += p.input.turn * 0.045;
    tank.angle += (p.input.aimAngle || 0) * 0.12;
    const drive = clamp(p.input.y, -1, 1) * (tank.vehicle ? 2.4 : 1.35);
    const strafe = clamp(p.input.x, -1, 1) * (tank.vehicle ? 0.22 : 0.42);
    moveTank(tank, Math.cos(tank.angle) * drive + Math.cos(tank.angle + Math.PI / 2) * strafe, Math.sin(tank.angle) * drive + Math.sin(tank.angle + Math.PI / 2) * strafe);
    p.x = tank.x;
    p.y = tank.y;
    p.angle = tank.angle;
    if (!tank.vehicle && p.input.fire && state.gameStarted && !building && now - tank.lastShot > 900) {
      tank.lastShot = now;
      state.shots.push({
        owner: p.id,
        x: tank.x + Math.cos(tank.angle) * 58,
        y: tank.y + Math.sin(tank.angle) * 58,
        vx: Math.cos(tank.angle) * 17,
        vy: Math.sin(tank.angle) * 17,
        damage: 85,
        explosive: true,
        tankShell: true,
        smoke: false,
        color: "#e2d26c",
        life: 58,
      });
    }
  }
}

function moveTank(tank, dx, dy) {
  const old = { x: tank.x, y: tank.y };
  tank.x = clamp(tank.x + dx, 80, state.width - 80);
  if (tankBlocked(tank)) tank.x = old.x;
  tank.y = clamp(tank.y + dy, 80, state.height - 80);
  if (tankBlocked(tank)) tank.y = old.y;
}

function tankBlocked(tank) {
  return state.walls.some((w) => tank.x > w.x - 42 && tank.x < w.x + w.w + 42 && tank.y > w.y - 34 && tank.y < w.y + w.h + 34);
}

function blocked(p, monster = false) {
  return state.walls.some((w) => p.x > w.x - 24 && p.x < w.x + w.w + 24 && p.y > w.y - 24 && p.y < w.y + w.h + 24) || (monster && gateClosedForMonsters() && insideGateDoor(p.x, p.y));
}

function gateClosedForMonsters(now = Date.now()) {
  return state.map === "fort" && state.gameStarted && now < state.gateClosedUntil;
}

function insideGateDoor(x, y) {
  const { dx, dy } = FORT_FIELD;
  return x >= dx + 500 && x <= dx + 700 && y >= dy + 88 && y <= dy + 248;
}

function updateBots(now) {
  const building = inBuildPhase(now);
  for (const bot of state.players.values()) {
    if (!bot.bot || bot.eliminated || bot.hp <= 0) continue;
    const brain = bot.brain || (bot.brain = {});
    const target = chooseBotTarget(bot);
    if (!target) {
      bot.input = { x: 0, y: 0.35, turn: 0.25, fire: false, aim: false, aimAngle: 0 };
      continue;
    }

    const dx = target.x - bot.x;
    const dy = target.y - bot.y;
    const dist = Math.hypot(dx, dy);
    const targetAngle = Math.atan2(dy, dx);
    const diff = angleDelta(targetAngle, bot.angle);
    const seesTarget = Math.abs(diff) < 0.42 && clearLine(bot.x, bot.y, target.x, target.y);

    if (now > (brain.nextThink || 0)) {
      brain.nextThink = now + 450 + Math.random() * 650;
      brain.strafe = Math.random() < 0.5 ? -1 : 1;
      brain.wander = targetAngle + (Math.random() - 0.5) * 0.8;
    }

    bot.input = {
      x: seesTarget ? brain.strafe * 0.55 : Math.sin(angleDelta(brain.wander, bot.angle)) * 0.6,
      y: dist > 260 ? 0.85 : dist < 125 ? -0.45 : 0.15,
      turn: clamp(diff * 1.8, -1, 1),
      fire: !building && seesTarget && dist < 760,
      aim: seesTarget,
      aimAngle: clamp(diff * 0.45, -0.22, 0.22),
    };
  }
}

function updateMonsters(now, building) {
  let activeMoves = 0;
  for (const monster of state.monsters) {
    if (monster.hp <= 0) {
      if (now > monster.aliveAt && monster.respawnsLeft > 0) respawnMonster(monster);
      continue;
    }
    if (building) continue;
    const target = chooseMonsterTarget(monster);
    if (!target) continue;
    const dx = target.x - monster.x;
    const dy = target.y - monster.y;
    const dist = Math.hypot(dx, dy) || 1;
    monster.angle = Math.atan2(dy, dx);
    if (dist > 850 && activeMoves > 240) continue;
    activeMoves++;
    if (dist > 34) moveMonster(monster, (dx / dist) * monster.speed, (dy / dist) * monster.speed);
    if (monster.weapon && dist < 680 && now - monster.lastShot > 1050 && clearLine(monster.x, monster.y, target.x, target.y)) {
      monster.lastShot = now;
      state.shots.push({
        owner: monster.id,
        x: monster.x + Math.cos(monster.angle) * 28,
        y: monster.y + Math.sin(monster.angle) * 28,
        vx: Math.cos(monster.angle) * 12,
        vy: Math.sin(monster.angle) * 12,
        damage: 8,
        explosive: false,
        smoke: false,
        color: "#9d50ff",
        life: 65,
      });
    }
    if (dist < 46 && !target.tankId && now - monster.lastAttack > 850) {
      target.hp = Math.max(0, target.hp - monster.damage);
      target.aliveAt = target.hp <= 0 ? now + 1800 : target.aliveAt;
      monster.lastAttack = now;
    }
  }
}

function updateDefenses(now) {
  for (const defense of state.buildBlocks) {
    if (defense.kind === "cannon") {
      if (now - defense.lastShot < 850) continue;
      const target = nearestMonster(defense.x + defense.w / 2, defense.y + defense.h / 2, 620);
      if (!target) continue;
      defense.lastShot = now;
      const angle = Math.atan2(target.y - defense.y, target.x - defense.x);
      state.shots.push({
        owner: defense.owner,
        x: defense.x + defense.w / 2,
        y: defense.y + defense.h / 2,
        vx: Math.cos(angle) * 15,
        vy: Math.sin(angle) * 15,
        damage: 18,
        explosive: false,
        smoke: false,
        color: "#d8c36a",
        life: 55,
      });
    }
    if (defense.kind === "flame") {
      if (now - defense.lastShot < 240) continue;
      defense.lastShot = now;
      for (const monster of state.monsters) {
        if (monster.hp > 0 && Math.hypot(monster.x - (defense.x + 24), monster.y - (defense.y + 24)) < 150) {
          monster.hp = Math.max(0, monster.hp - 6);
          monster.aliveAt = monster.hp <= 0 ? now + 3500 : monster.aliveAt;
          state.explosions.push({ x: monster.x, y: monster.y, created: now, radius: 38 });
        }
      }
    }
  }
}

function updateTraps(now) {
  for (const trap of state.traps) {
    if (!trap.active) continue;
    const target = state.monsters.find((monster) => monster.hp > 0 && Math.hypot(monster.x - trap.x, monster.y - trap.y) < trap.radius);
    if (!target) continue;
    trap.active = false;
    state.explosions.push({ x: trap.x, y: trap.y, created: now, radius: trap.radius * 2.2 });
    for (const monster of state.monsters) {
      if (monster.hp <= 0) continue;
      const d = Math.hypot(monster.x - trap.x, monster.y - trap.y);
      if (d > trap.radius * 2.2) continue;
      const wasAlive = monster.hp > 0;
      monster.hp = Math.max(0, monster.hp - Math.round((1 - d / (trap.radius * 2.2)) * 95));
      monster.hitAt = now;
      monster.aliveAt = monster.hp <= 0 ? now + 3500 : monster.aliveAt;
      if (wasAlive && monster.hp <= 0) awardPoints("fort", 200);
    }
  }
}

function nearestMonster(x, y, range) {
  return state.monsters
    .filter((m) => m.hp > 0 && Math.hypot(m.x - x, m.y - y) <= range)
    .sort((a, b) => Math.hypot(a.x - x, a.y - y) - Math.hypot(b.x - x, b.y - y))[0];
}

function chooseMonsterTarget(monster) {
  const living = [...state.players.values()].filter((p) => !p.eliminated && p.hp > 0);
  return living.sort((a, b) => Math.hypot(monster.x - a.x, monster.y - a.y) - Math.hypot(monster.x - b.x, monster.y - b.y))[0];
}

function moveMonster(monster, dx, dy) {
  const old = { x: monster.x, y: monster.y };
  const slow = monsterInTrench(monster) ? 0.42 : 1;
  dx *= slow;
  dy *= slow;
  monster.x = clamp(monster.x + dx, 30, state.width - 30);
  if (blocked(monster, true)) monster.x = old.x;
  monster.y = clamp(monster.y + dy, 30, state.height - 30);
  if (blocked(monster, true)) monster.y = old.y;
}

function monsterInTrench(monster) {
  if (state.map !== "fort") return false;
  return (maps.fort.features.trenches || []).some((trench) => rectHit(monster.x, monster.y, trench));
}

function respawnMonster(monster) {
  const spawn = monsterSpawn(monster.index);
  monster.x = spawn.x;
  monster.y = spawn.y;
  monster.hp = monster.maxHp;
  monster.aliveAt = 0;
  monster.lastAttack = 0;
  monster.lastShot = 0;
  monster.respawnsLeft = Math.max(0, monster.respawnsLeft - 1);
}

function chooseBotTarget(bot) {
  if (state.map === "fort") {
    return state.monsters
      .filter((monster) => monster.hp > 0)
      .sort((a, b) => Math.hypot(bot.x - a.x, bot.y - a.y) - Math.hypot(bot.x - b.x, bot.y - b.y))[0];
  }
  const humans = [...state.players.values()].filter((p) => !p.bot && !p.eliminated && p.hp > 0);
  const pool = humans.length ? humans : [...state.players.values()].filter((p) => p.id !== bot.id && !p.eliminated && p.hp > 0);
  return pool.sort((a, b) => Math.hypot(bot.x - a.x, bot.y - a.y) - Math.hypot(bot.x - b.x, bot.y - b.y))[0];
}

function angleDelta(a, b) {
  return Math.atan2(Math.sin(a - b), Math.cos(a - b));
}

function clearLine(x1, y1, x2, y2) {
  const dist = Math.hypot(x2 - x1, y2 - y1);
  const steps = Math.max(1, Math.floor(dist / 18));
  for (let i = 1; i < steps; i++) {
    const t = i / steps;
    const x = x1 + (x2 - x1) * t;
    const y = y1 + (y2 - y1) * t;
    if (state.walls.some((w) => rectHit(x, y, w))) return false;
  }
  return true;
}

function buildBlock(p, mode, item = "stone") {
  if (!p || p.hp <= 0 || p.eliminated) return;
  p.buildKit ||= { ...START_BUILD_KIT };
  const angle = p.angle + (p.input.aimAngle || 0);
  if (mode === "break") {
    const hit = findLookBlock(p.x, p.y, angle, 240);
    if (!hit) return;
    state.buildBlocks = state.buildBlocks.filter((b) => b.id !== hit.id);
    state.walls = state.walls.filter((w) => w.id !== hit.id);
    if (hit.kind === "cannon") p.buildKit.cannon++;
    else if (hit.kind === "flame") p.buildKit.flame++;
    else p.buildKit.barricade++;
    broadcast({ type: "toast", message: `${p.name} picked up ${defenseName(hit.kind)}` });
    return;
  }

  const grid = 48;
  const bx = Math.round((p.x + Math.cos(angle) * 120) / grid) * grid - grid / 2;
  const by = Math.round((p.y + Math.sin(angle) * 120) / grid) * grid - grid / 2;
  const kind = item === "cannon" ? "cannon" : item === "flame" ? "flame" : "barricade";
  if ((p.buildKit[kind] || 0) <= 0) {
    send(p.id, { type: "toast", message: `No ${defenseName(kind)} left` });
    return;
  }
  const block = { id: `block-${Date.now()}-${Math.random().toString(16).slice(2)}`, x: bx, y: by, w: grid, h: grid, built: true, kind, owner: p.id, lastShot: 0 };
  if (state.buildBlocks.length >= 60) return;
  if (bx < 110 || by < 110 || bx + grid > state.width - 110 || by + grid > state.height - 110) return;
  if (state.walls.some((w) => overlap(block, w))) return;
  if ([...state.players.values()].some((other) => !other.eliminated && Math.hypot(other.x - (bx + grid / 2), other.y - (by + grid / 2)) < 54)) return;
  state.buildBlocks.push(block);
  if (kind === "barricade") state.walls.push(block);
  p.buildKit[kind]--;
  broadcast({ type: "toast", message: `${p.name} placed ${defenseName(kind)}` });
}

function defenseName(kind) {
  if (kind === "cannon") return "self-aiming cannon";
  if (kind === "flame") return "flamethrower";
  return "barricade";
}

function findLookBlock(x, y, angle, maxDist) {
  const dx = Math.cos(angle);
  const dy = Math.sin(angle);
  for (let d = 24; d <= maxDist; d += 8) {
    const px = x + dx * d;
    const py = y + dy * d;
    const block = state.buildBlocks.find((b) => rectHit(px, py, b));
    if (block) return block;
  }
  return null;
}

function overlap(a, b) {
  return a.x < b.x + b.w && a.x + a.w > b.x && a.y < b.y + b.h && a.y + a.h > b.y;
}

function rectHit(x, y, w) {
  return x >= w.x && x <= w.x + w.w && y >= w.y && y <= w.y + w.h;
}

function shoot(p, now) {
  if (!state.gameStarted) return;
  if (inBuildPhase(now)) return;
  if (!p.weapon || p.parachuting) return;
  if (!p.bot && !canUseWeapon(p, p.weapon)) return;
  const w = weapon(p.weapon);
  if (now - p.lastShot < w.rate) return;
  p.lastShot = now;
  const base = p.angle + (p.input.aimAngle || 0);
  const angle = base + (Math.random() - 0.5) * w.spread * (p.input.aim ? 0.35 : 1);
  if (w.id === "laser") {
    fireLaser(p, angle, now);
    return;
  }
  if (w.id === "shotgun") {
    fireShotgun(p, base, w);
    return;
  }
  if (w.guided) {
    fireGuidedMissile(p, base, w);
    return;
  }
  if (w.tripwire) {
    fireTripwireGun(p, base, w);
    return;
  }
  if (w.id === "c4") {
    plantC4(p, base, w, now);
    return;
  }
  state.shots.push({
    owner: p.id,
    x: p.x + Math.cos(angle) * 28,
    y: p.y + Math.sin(angle) * 28,
    vx: Math.cos(angle) * (w.speed / 60),
    vy: Math.sin(angle) * (w.speed / 60),
    damage: w.damage,
    oneShot: Boolean(w.oneShot),
    explosive: Boolean(w.explosive),
    smoke: Boolean(w.smoke),
    blastRadius: w.blastRadius,
    playerBlastRadius: w.playerBlastRadius,
    color: w.color,
    life: w.explosive ? 24 : w.smoke ? 44 : 70,
  });
}

function fireTripwireGun(p, angle, w) {
  const hit = findWallHit(p.x + Math.cos(angle) * 28, p.y + Math.sin(angle) * 28, angle, 1400);
  if (!hit) {
    send(p.id, { type: "toast", message: "Shoot a wall to place the laser" });
    return;
  }
  addBulletHole(hit.x, hit.y);
  if (!p.pendingTripwire) {
    p.pendingTripwire = { x: hit.x, y: hit.y };
    send(p.id, { type: "toast", message: "Tripwire point 1 set. Shoot another wall." });
    return;
  }
  const first = p.pendingTripwire;
  p.pendingTripwire = null;
  if (Math.hypot(first.x - hit.x, first.y - hit.y) < 90) {
    send(p.id, { type: "toast", message: "Second wall is too close" });
    return;
  }
  state.tripwires.push({
    id: crypto.randomUUID(),
    owner: p.id,
    ax: first.x,
    ay: first.y,
    bx: hit.x,
    by: hit.y,
    active: true,
    created: Date.now(),
  });
  send(p.id, { type: "toast", message: "Laser tripwire armed" });
}

function findWallHit(x, y, angle, maxDistance) {
  const dx = Math.cos(angle);
  const dy = Math.sin(angle);
  for (let d = 12; d <= maxDistance; d += 8) {
    const px = x + dx * d;
    const py = y + dy * d;
    if (px < 0 || py < 0 || px > state.width || py > state.height) return { x: clamp(px, 0, state.width), y: clamp(py, 0, state.height) };
    if (state.walls.some((wall) => rectHit(px, py, wall))) return { x: px, y: py };
  }
  return null;
}

function updateTripwires(now) {
  for (const wire of state.tripwires) {
    if (!wire.active) continue;
    let tripped = false;
    for (const monster of state.monsters) {
      if (monster.hp <= 0) continue;
      if (distanceToSegment(monster.x, monster.y, wire.ax, wire.ay, wire.bx, wire.by) > monster.radius + 10) continue;
      monster.hp = 0;
      monster.hitAt = now;
      monster.aliveAt = now + 3500;
      awardPoints(wire.owner, 200);
      tripped = true;
    }
    if (playerDamageAllowed(wire.owner)) {
      for (const p of state.players.values()) {
        if (p.id === wire.owner || p.eliminated || p.hp <= 0 || p.tankId) continue;
        if (distanceToSegment(p.x, p.y, wire.ax, wire.ay, wire.bx, wire.by) > 24) continue;
        p.hp = 0;
        p.aliveAt = Date.now() + 1800;
        if (p.respawnsLeft <= 0) {
          p.eliminated = true;
          p.aliveAt = 0;
          p.input = { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 };
          broadcast({ type: "toast", message: `${p.name} is out of respawns` });
          checkLastSurvivor();
        }
        awardPoints(wire.owner, 100);
        tripped = true;
      }
    }
    if (tripped) {
      wire.active = false;
      state.explosions.push({ x: (wire.ax + wire.bx) / 2, y: (wire.ay + wire.by) / 2, created: now, radius: 72 });
    }
  }
}

function distanceToSegment(px, py, ax, ay, bx, by) {
  const abx = bx - ax;
  const aby = by - ay;
  const lenSq = abx * abx + aby * aby || 1;
  const t = clamp(((px - ax) * abx + (py - ay) * aby) / lenSq, 0, 1);
  const x = ax + abx * t;
  const y = ay + aby * t;
  return Math.hypot(px - x, py - y);
}

function updateGuidedShot(s) {
  const owner = state.players.get(s.owner);
  if (!owner || owner.eliminated || owner.hp <= 0) return;
  const turn = clamp((owner.input.turn || 0) + (owner.input.aimAngle || 0) * 0.85, -1, 1);
  s.angle += turn * 0.075;
  s.altitude = clamp((s.altitude || 70) + (owner.input.y || 0) * 4.5, -80, 180);
  const diveBoost = s.altitude < -20 ? 1.25 : 1;
  const climbDrag = s.altitude > 120 ? 0.82 : 1;
  const speed = (s.speed / 60) * diveBoost * climbDrag;
  s.vx = Math.cos(s.angle) * speed;
  s.vy = Math.sin(s.angle) * speed;
}

function fireGuidedMissile(p, base, w) {
  if (state.shots.some((s) => s.owner === p.id && s.guided)) {
    send(p.id, { type: "toast", message: "Guide your missile first" });
    return;
  }
  state.shots.push({
    owner: p.id,
    x: p.x + Math.cos(base) * 36,
    y: p.y + Math.sin(base) * 36,
    vx: Math.cos(base) * (w.speed / 60),
    vy: Math.sin(base) * (w.speed / 60),
    angle: base,
    speed: w.speed,
    altitude: 70,
    damage: w.damage,
    explosive: true,
    guided: true,
    annihilate: true,
    blastRadius: w.blastRadius,
    playerBlastRadius: w.playerBlastRadius,
    color: w.color,
    life: 150,
  });
}

function plantC4(p, angle, w, now) {
  if (p.c4Used) {
    send(p.id, { type: "toast", message: "C4 already used this game" });
    return;
  }
  p.c4Used = true;
  const x = clamp(p.x + Math.cos(angle) * 48, 16, state.width - 16);
  const y = clamp(p.y + Math.sin(angle) * 48, 16, state.height - 16);
  state.placedC4.push({
    id: crypto.randomUUID(),
    owner: p.id,
    x,
    y,
    damage: w.damage,
    blastRadius: w.blastRadius || 170,
    playerBlastRadius: w.playerBlastRadius || 130,
    armedAt: now + 650,
  });
  send(p.id, { type: "toast", message: "C4 planted" });
}

function updatePlacedC4(now) {
  for (let i = state.placedC4.length - 1; i >= 0; i--) {
    const c4 = state.placedC4[i];
    if (now < c4.armedAt) continue;
    let triggered = false;
    for (const monster of state.monsters) {
      if (monster.hp > 0 && Math.hypot(monster.x - c4.x, monster.y - c4.y) < monster.radius + 36) {
        triggered = true;
        break;
      }
    }
    if (!triggered) {
      for (const p of state.players.values()) {
        if (!p.eliminated && p.hp > 0 && !p.tankId && Math.hypot(p.x - c4.x, p.y - c4.y) < 42) {
          triggered = true;
          break;
        }
      }
    }
    if (triggered) {
      boom({ ...c4, explosive: true }, false);
      state.placedC4.splice(i, 1);
    }
  }
}

function fireShotgun(p, base, w) {
  const pellets = w.pellets || 7;
  const aimTighten = p.input.aim ? 0.55 : 1;
  for (let i = 0; i < pellets; i++) {
    const centered = pellets === 1 ? 0 : (i / (pellets - 1) - 0.5);
    const randomKick = (Math.random() - 0.5) * w.spread * 0.28;
    const angle = base + centered * w.spread * aimTighten + randomKick;
    state.shots.push({
      owner: p.id,
      x: p.x + Math.cos(angle) * 28,
      y: p.y + Math.sin(angle) * 28,
      vx: Math.cos(angle) * (w.speed / 60),
      vy: Math.sin(angle) * (w.speed / 60),
      damage: w.damage,
      explosive: false,
      smoke: false,
      color: w.color,
      life: 32,
    });
  }
}

function fireLaser(p, angle, now) {
  const dx = Math.cos(angle);
  const dy = Math.sin(angle);
  let endX = p.x + dx * 1300;
  let endY = p.y + dy * 1300;
  for (let d = 24; d <= 1300; d += 18) {
    const x = p.x + dx * d;
    const y = p.y + dy * d;
    if (x < 0 || y < 0 || x > state.width || y > state.height || state.walls.some((wall) => rectHit(x, y, wall))) {
      endX = x;
      endY = y;
      break;
    }
  }
  const length = Math.hypot(endX - p.x, endY - p.y);
  for (const monster of state.monsters) {
    if (monster.hp <= 0) continue;
    const mx = monster.x - p.x;
    const my = monster.y - p.y;
    const along = mx * dx + my * dy;
    if (along < 0 || along > length) continue;
    const side = Math.abs(mx * dy - my * dx);
    if (side <= monster.radius + 12) {
      monster.hp = 0;
      monster.hitAt = now;
      monster.aliveAt = now + 3500;
      awardPoints(p.id, 200);
    }
  }
  state.shots.push({
    owner: p.id,
    x: p.x + dx * 28,
    y: p.y + dy * 28,
    vx: dx * 42,
    vy: dy * 42,
    damage: 0,
    explosive: false,
    smoke: false,
    color: "#ff3131",
    life: Math.max(8, Math.ceil(length / 42)),
  });
}

function boom(s, smoke) {
  if (smoke) {
    state.smoke.push({ x: s.x, y: s.y, created: Date.now() });
    return;
  }
  const now = Date.now();
  const radius = s.tankShell ? 145 : s.blastRadius || 115;
  state.explosions.push({ x: s.x, y: s.y, created: now, radius });
  if (s.tankShell) {
    const hits = state.monsters
      .filter((monster) => monster.hp > 0 && Math.hypot(monster.x - s.x, monster.y - s.y) < radius)
      .sort((a, b) => Math.hypot(a.x - s.x, a.y - s.y) - Math.hypot(b.x - s.x, b.y - s.y))
      .slice(0, 3);
    for (const monster of hits) {
      monster.hp = 0;
      monster.hitAt = now;
      monster.aliveAt = now + 3500;
      awardPoints(s.owner, 200);
    }
    return;
  }
  for (const monster of state.monsters) {
    if (monster.hp > 0) {
      const d = Math.hypot(monster.x - s.x, monster.y - s.y);
      if (d < radius) {
        const wasAlive = monster.hp > 0;
        monster.hp = s.annihilate ? 0 : Math.max(0, monster.hp - Math.round((1 - d / radius) * s.damage * 1.35));
        monster.hitAt = now;
        monster.aliveAt = monster.hp <= 0 ? now + 3500 : monster.aliveAt;
        if (wasAlive && monster.hp <= 0) awardPoints(s.owner, 200);
      }
    }
  }
  if (!playerDamageAllowed(s.owner)) return;
  const playerRadius = s.playerBlastRadius || 90;
  for (const p of state.players.values()) {
    if ((s.annihilate || p.id !== s.owner) && !p.tankId && !p.eliminated && p.hp > 0) {
      const d = Math.hypot(p.x - s.x, p.y - s.y);
      if (d < playerRadius) {
        p.hp = s.annihilate ? 0 : Math.max(0, p.hp - Math.round((1 - d / playerRadius) * s.damage * 1.15));
        if (p.hp <= 0) {
          p.hp = 0;
          p.aliveAt = Date.now() + 1800;
          if (p.respawnsLeft <= 0) {
            p.eliminated = true;
            p.aliveAt = 0;
            p.input = { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 };
            broadcast({ type: "toast", message: `${p.name} is out of respawns` });
            checkLastSurvivor();
          }
          awardPoints(s.owner, 100);
        }
      }
    }
  }
}

function awardPoints(ownerId, points) {
  const owner = state.players.get(ownerId);
  if (!owner) return;
  owner.score += points;
  if (!owner.bot && owner.profileId) {
    const record = recordFor(owner.profileId);
    if (points === 100) record.playerKills = (record.playerKills || 0) + 1;
    if (points === 200) record.monsterKills = (record.monsterKills || 0) + 1;
    syncPlayerRecord(owner);
  }
}

function playerMaxHp(p) {
  return 100 + (p.inventory || []).reduce((sum, itemId) => sum + (shopItems[itemId]?.healthBonus || 0), 0);
}

function resetPlayerHealth(p) {
  p.maxHp = playerMaxHp(p);
  p.hp = p.maxHp;
}

function buyShopItem(p, itemId) {
  const item = shopItems[String(itemId || "")];
  if (!p || p.bot || !item) return;
  p.inventory ||= [];
  if (p.inventory.includes(itemId)) {
    if (item.weaponId) p.weapon = item.weaponId;
    send(p.id, { type: "toast", message: item.weaponId ? `Equipped ${item.name}` : `Already owns ${item.name}` });
    return;
  }
  if (p.score < item.price) {
    send(p.id, { type: "toast", message: `Need ${item.price} points for ${item.name}` });
    return;
  }
  p.score -= item.price;
  if (item.healthBonus) applyGear(p, itemId);
  else p.inventory.push(itemId);
  if (item.weaponId) p.weapon = item.weaponId;
  syncPlayerRecord(p);
  send(p.id, { type: "toast", message: item.weaponId ? `Bought and equipped ${item.name}` : `Bought ${item.name}` });
}

function applyGear(p, itemId) {
  const item = shopItems[itemId];
  if (!p || !item?.healthBonus) return;
  p.inventory ||= [];
  if (p.inventory.includes(itemId)) return;
  if (!p.inventory.includes(itemId)) p.inventory.push(itemId);
  p.maxHp = Math.max(p.maxHp || 100, 100) + item.healthBonus;
  p.hp = Math.min(p.maxHp, (p.hp || 0) + item.healthBonus);
  syncPlayerRecord(p);
}

function checkLastSurvivor() {
  if (state.lastSurvivorAwarded) return;
  const humans = [...state.players.values()].filter((p) => !p.bot);
  if (state.roundHumanParticipants < 2) return;
  const living = humans.filter((p) => !p.eliminated && p.hp > 0);
  if (living.length === 1) {
    living[0].score += 300;
    if (living[0].profileId) {
      const record = recordFor(living[0].profileId);
      record.wins = (record.wins || 0) + 1;
      syncPlayerRecord(living[0]);
    }
    state.lastSurvivorAwarded = true;
    state.gameStarted = false;
    state.roundResult = { type: "last-survivor", winnerId: living[0].id, winnerName: living[0].name };
    broadcast({ type: "toast", message: `${living[0].name} gets 300 points as last survivor` });
  }
}

function addBulletHole(x, y) {
  state.bulletHoles.push({
    x: clamp(x, 0, state.width),
    y: clamp(y, 0, state.height),
    size: 8 + Math.random() * 7,
    seed: Math.random(),
  });
  if (state.bulletHoles.length > 90) state.bulletHoles.shift();
}

function respawn(p) {
  if (p.respawnsLeft <= 0) {
    p.eliminated = true;
    p.hp = 0;
    p.input = { x: 0, y: 0, turn: 0, fire: false, aim: false, aimAngle: 0 };
    return;
  }
  p.respawnsLeft--;
  resetPlayerHealth(p);
  p.tankId = null;
  p.machineGunId = null;
  placePlayerForMap(p, Math.floor(Math.random() * 20));
  p.aliveAt = 0;
}

function placePlayerForMap(p, index) {
  if (state.map === "fort") {
    const voidZone = maps.fort.features.void;
    p.x = voidZone.x + 46 + (index % 8) * 38;
    p.y = voidZone.y + 42 + (Math.floor(index / 8) % 3) * 34;
    p.angle = -Math.PI / 2;
    return;
  }
  if (state.map === "island") {
    p.x = 520 + (index % 8) * 280;
    p.y = 330 + (index % 4) * 70;
    p.angle = Math.PI / 2;
    return;
  }
  const preferred = index % 2 ? { x: 1030, y: 610 } : { x: 160, y: 160 };
  const spawn = nearestOpenPlayerSpawn(preferred.x, preferred.y);
  p.x = spawn.x;
  p.y = spawn.y;
  p.angle = index % 2 ? Math.PI : 0;
}

function nearestOpenPlayerSpawn(preferredX, preferredY) {
  const open = (x, y) => {
    if (x < 32 || y < 32 || x > state.width - 32 || y > state.height - 32) return false;
    return !state.walls.some((w) => x > w.x - 24 && x < w.x + w.w + 24 && y > w.y - 24 && y < w.y + w.h + 24);
  };
  if (open(preferredX, preferredY)) return { x: preferredX, y: preferredY };
  for (let radius = 40; radius <= Math.max(state.width, state.height); radius += 40) {
    for (let step = 0; step < 24; step++) {
      const angle = (Math.PI * 2 * step) / 24;
      const x = Math.round(preferredX + Math.cos(angle) * radius);
      const y = Math.round(preferredY + Math.sin(angle) * radius);
      if (open(x, y)) return { x, y };
    }
  }
  return { x: state.width / 2, y: state.height / 2 };
}

function setMap(id) {
  state.map = id;
  state.walls = maps[id].walls;
  state.width = maps[id].width || 1200;
  state.height = maps[id].height || 780;
  state.gameStarted = false;
  state.buildPhaseEndsAt = 0;
  state.gateClosedUntil = 0;
  state.fortWinAt = 0;
  resetIslandCircle(0);
  state.lastSurvivorAwarded = false;
  state.shots = [];
  state.placedC4 = [];
  state.tripwires = [];
  state.bulletHoles = [];
  state.explosions = [];
  state.pickups = [];
  state.smoke = [];
  state.supplyDrops = [];
  state.nextSupplyDropAt = 0;
  state.buildBlocks = [];
  state.traps = [];
  resetMonsters();
  resetTanks();
  resetMachineGuns();
  resetFortDefenses();
  let i = 0;
  for (const p of state.players.values()) {
    resetPlayerHealth(p);
    p.respawnsLeft = MAX_RESPAWNS;
    p.eliminated = false;
    p.buildKit = { ...START_BUILD_KIT };
    p.tankId = null;
    p.machineGunId = null;
    p.c4Used = false;
    p.floor = 1;
    p.foundWeapons = [];
    p.parachuting = false;
    p.altitude = 0;
    p.outsideCircleAt = 0;
    if (state.map === "island") {
      p.weapon = null;
      p.respawnsLeft = 0;
    } else if (!p.weapon) {
      p.weapon = weapons[i % weapons.length].id;
    }
    placePlayerForMap(p, i);
    if (!p.bot && p.profileId) {
      const record = recordFor(p.profileId);
      record.gamesPlayed = (record.gamesPlayed || 0) + 1;
      syncPlayerRecord(p);
    }
    i++;
  }
  startRound();
}

function startRound() {
  state.gameStarted = true;
  state.lastSurvivorAwarded = false;
  state.roundId++;
  state.roundHumanParticipants = humanPlayers().length;
  state.roundResult = null;
  state.buildPhaseEndsAt = Date.now();
  state.gateClosedUntil = state.map === "fort" ? Date.now() + 30000 : 0;
  state.fortWinAt = state.map === "fort" ? Date.now() + 60000 : 0;
  resetIslandCircle(Date.now());
  state.shots = [];
  state.placedC4 = [];
  state.tripwires = [];
  state.bulletHoles = [];
  state.explosions = [];
  state.smoke = [];
  state.traps = [];
  state.supplyDrops = [];
  state.nextSupplyDropAt = state.map === "island" ? Date.now() + 20000 : 0;
  let i = 0;
  for (const p of state.players.values()) {
    resetPlayerHealth(p);
    p.respawnsLeft = MAX_RESPAWNS;
    p.eliminated = false;
    p.aliveAt = 0;
    p.tankId = null;
    p.machineGunId = null;
    p.c4Used = false;
    p.floor = 1;
    p.foundWeapons = [];
    p.parachuting = state.map === "island";
    p.altitude = state.map === "island" ? 1200 : 0;
    p.outsideCircleAt = 0;
    if (state.map === "island") {
      p.weapon = null;
      p.respawnsLeft = 0;
    } else if (!p.weapon) {
      p.weapon = weapons[i % weapons.length].id;
    }
    placePlayerForMap(p, i);
    i++;
  }
  resetMonsters();
  resetTanks();
  resetMachineGuns();
  resetFortDefenses();
  if (state.map === "island") spawnIslandLoot();
  broadcast({ type: "toast", message: state.map === "fort" ? "Gate sealed for 30 seconds. Defend the castle." : state.map === "island" ? "Steer your parachute. Pick a landing spot." : "Round started." });
}

function spawnPickup() {
  for (let tries = 0; tries < 20; tries++) {
    const item = {
      x: 90 + Math.random() * (state.width - 180),
      y: 90 + Math.random() * (state.height - 180),
      weapon: weapons[Math.floor(Math.random() * weapons.length)].id,
    };
    if (!state.walls.some((w) => rectHit(item.x, item.y, w))) {
      state.pickups.push(item);
      return;
    }
  }
}

function spawnIslandLoot() {
  state.pickups = [];
  const lootWeapons = weapons.filter((w) => !["smoke"].includes(w.id));
  const gearLoot = ["vest", "helmet", "shield"];
  const spots = [
    [890, 820], [1010, 910], [1480, 760], [1630, 870],
    [2130, 950], [2260, 1060], [760, 1940], [900, 2040],
    [1580, 1990], [1740, 2160], [2400, 1880], [2570, 2020],
    [1370, 1460], [1560, 1500], [1770, 1460], [640, 1220],
    [1110, 2460], [2050, 2440], [2700, 1460], [500, 2600],
    [1320, 2780], [2180, 2800], [2880, 980], [380, 780],
    [2550, 620], [520, 1540], [2860, 2100], [940, 660],
  ];
  spots.forEach(([x, y], index) => {
    state.pickups.push({
      x,
      y,
      ...(index % 5 === 4 ? { gear: gearLoot[Math.floor(index / 5) % gearLoot.length] } : { weapon: lootWeapons[index % lootWeapons.length].id }),
    });
  });
}

function publicWorld() {
  return {
    width: state.width,
    height: state.height,
    map: state.map,
    mode: currentGameMode(),
    humanPlayerCount: humanPlayers().length,
    humanPlayerCapacity: roomHumanCapacity(),
    aiEnabled: state.aiEnabled,
    gameStarted: state.gameStarted,
    roundId: state.roundId,
    roundResult: state.roundResult,
    buildPhaseLeft: state.gameStarted ? Math.max(0, Math.ceil((state.buildPhaseEndsAt - Date.now()) / 1000)) : 0,
    gateClosedLeft: gateClosedForMonsters() ? Math.max(0, Math.ceil((state.gateClosedUntil - Date.now()) / 1000)) : 0,
    fortWinLeft: state.map === "fort" && state.gameStarted && state.fortWinAt ? Math.max(0, Math.ceil((state.fortWinAt - Date.now()) / 1000)) : 0,
    safetyCircle: state.safetyCircle ? {
      x: state.safetyCircle.x,
      y: state.safetyCircle.y,
      radius: state.safetyCircle.radius,
      nextShrinkLeft: Math.max(0, Math.ceil((state.safetyCircle.nextShrinkAt - Date.now()) / 1000)),
    } : null,
    islandDropLeft: state.map === "island" && state.gameStarted ? Math.max(0, Math.ceil((state.islandDropUntil - Date.now()) / 1000)) : 0,
    maps: Object.fromEntries(Object.entries(maps).map(([id, map]) => [id, { name: map.name, colors: map.colors }])),
    features: maps[state.map].features || null,
    walls: state.walls,
    buildBlocks: state.buildBlocks,
    placedC4: state.placedC4,
    tripwires: state.tripwires,
    traps: state.traps,
    players: [...state.players.values()].map(({ input, lastShot, aliveAt, brain, profileId, ...p }) => ({
      ...p,
      circleGraceLeft: p.outsideCircleAt ? Math.max(0, Math.ceil((SAFETY_GRACE_MS - (Date.now() - p.outsideCircleAt)) / 1000)) : 0,
    })),
    monsters: state.monsters,
    tanks: state.tanks,
    machineGuns: state.machineGuns,
    shots: state.shots,
    bulletHoles: state.bulletHoles,
    explosions: state.explosions,
    pickups: state.pickups,
    supplyDrops: state.supplyDrops,
    smoke: state.smoke,
  };
}

function resetMonsters() {
  if (state.map !== "fort") {
    state.monsters = [];
    return;
  }
  state.monsters = Array.from({ length: MONSTER_COUNT }, (_, index) => {
    const spawn = monsterSpawn(index);
    return {
      id: `monster-${index + 1}`,
      index,
      name: `Void ${index + 1}`,
      x: spawn.x,
      y: spawn.y,
      angle: Math.PI / 2,
      hp: 75 + (index % 4) * 12,
      maxHp: 75 + (index % 4) * 12,
      radius: 23,
      speed: 1.75 + (index % 5) * 0.16,
      damage: 7,
      lastAttack: 0,
      lastShot: 0,
      aliveAt: 0,
      respawnsLeft: 1,
      weapon: Math.random() < 0.01 ? "void-rifle" : null,
      color: ["#2b102f", "#3c1b54", "#1b3b34", "#5b2020"][index % 4],
    };
  });
}

function monsterSpawn(index) {
  const { dx, dy } = FORT_FIELD;
  const side = index % 4;
  if (side === 0) return { x: dx + 120 + ((index * 67) % 960), y: dy - 520 };
  if (side === 1) return { x: dx + 1420, y: dy - 260 + ((index * 53) % 1280) };
  if (side === 2) return { x: dx + 120 + ((index * 71) % 960), y: dy + 1280 };
  return { x: dx - 520, y: dy - 260 + ((index * 59) % 1280) };
}

function tickRooms() {
  for (const room of rooms.values()) {
    if (!room.initialized) continue;
    state = room;
    tick();
  }
}

setInterval(tickRooms, 1000 / 60);
server.listen(PORT, HOST, () => {
  console.log(`Open on this computer: http://localhost:${PORT}`);
  if (HOST === "0.0.0.0") {
    for (const addr of localAddresses()) console.log(`Open from another device on Wi-Fi: ${addr}`);
  }
});

--- public/index.html ---
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no" />
    <meta name="theme-color" content="#20252a" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-title" content="Howie's Two Player Battle" />
    <title>Howie's Two Player Battle</title>
    <link rel="manifest" href="/manifest.webmanifest" />
    <link rel="apple-touch-icon" href="/assets/gun-duel-cover.png" />
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <main class="shell">
      <section class="topbar">
        <div>
          <h1>Howie's Two Player Battle</h1>
          <p id="status">Connecting...</p>
        </div>
        <div class="hud">
          <button id="menuBtn" type="button">Menu</button>
          <label>
            Name
            <input id="name" maxlength="16" placeholder="Player" />
          </label>
          <label>
            Map
            <select id="mapSelect">
              <option value="warehouse">Warehouse</option>
              <option value="desert">Desert Base</option>
              <option value="rooftops">City Rooftops</option>
              <option value="forest">Forest Training Arena</option>
              <option value="island">Island Drop</option>
              <option value="fort">Fort Building</option>
            </select>
          </label>
          <button id="copyLink" type="button">Copy invite</button>
        </div>
      </section>

      <section class="stage">
        <canvas id="game" width="1200" height="780"></canvas>
        <div id="introCover" class="intro-cover" aria-label="Howie's Two Player Battle opening cover">
          <div class="intro-title">
            <span>TACTICAL GUN DUEL</span>
            <h2>HOWIE'S TWO PLAYER BATTLE</h2>
            <strong id="introCountdown">3</strong>
          </div>
        </div>
        <div id="toast" class="toast" hidden></div>
        <div id="gameMenu" class="game-menu">
          <div class="menu-panel">
            <div class="menu-head">
              <div>
                <h2>Howie's Two Player Battle</h2>
                <p id="modeDescription">1v1 local Wi-Fi duel</p>
                <p class="points-line">Your points: <strong id="menuPoints">0</strong></p>
                <div class="record-line" aria-label="Player record">
                  <span>Games <strong id="recordGames">0</strong></span>
                  <span>Wins <strong id="recordWins">0</strong></span>
                  <span>Player KOs <strong id="recordPlayerKills">0</strong></span>
                  <span>Monster KOs <strong id="recordMonsterKills">0</strong></span>
                </div>
              </div>
              <button id="closeMenu" type="button">Resume</button>
            </div>
            <div class="menu-grid">
              <section>
                <h3>Map</h3>
                <div class="menu-maps">
                  <button type="button" data-map="warehouse">Warehouse</button>
                  <button type="button" data-map="desert">Desert Base</button>
                  <button type="button" data-map="rooftops">City Rooftops</button>
                  <button type="button" data-map="forest">Rainforest</button>
                  <button type="button" data-map="island">Island Drop</button>
                  <button type="button" data-map="fort">Fort Building</button>
                </div>
              </section>
              <section>
                <h3>Controls</h3>
                <dl class="controls-list">
                  <div><dt>Move</dt><dd>WASD</dd></div>
                  <div><dt>Turn</dt><dd>Arrow keys</dd></div>
                  <div><dt>Aim</dt><dd>Q</dd></div>
                  <div><dt>Fire</dt><dd>Space / Fire button</dd></div>
                  <div><dt>Vehicle</dt><dd>T</dd></div>
                  <div><dt>Heavy gun</dt><dd>Y</dd></div>
                  <div><dt>Defenses</dt><dd>Built in</dd></div>
                </dl>
              </section>
              <section>
                <h3>Join</h3>
                <p class="join-link">Second device: <span id="joinLink">http://192.168.0.159:4186</span></p>
                <button id="menuCopy" type="button">Copy invite</button>
                <label class="ai-setting" for="aiToggle">
                  <span><strong>AI Players</strong><small>Add 20 AI to this map</small></span>
                  <input id="aiToggle" type="checkbox" />
                </label>
              </section>
              <section>
                <h3>Weapons</h3>
                <p>Pick up rifles, Longshot, frag, and smoke in the arena.</p>
              </section>
              <section class="shop-panel">
                <h3>Shop</h3>
                <div class="shop-list">
                  <button type="button" data-shop="vest">
                    <img src="/assets/shop/armor-vest.png" alt="Tactical vest" />
                    <span>Bulletproof Vest</span>
                    <strong>200</strong>
                  </button>
                  <button type="button" data-shop="helmet">
                    <img src="/assets/shop/combat-helmet.png" alt="Combat helmet" />
                    <span>Helmet</span>
                    <strong>300</strong>
                  </button>
                  <button type="button" data-shop="laser">
                    <img src="/assets/shop/energy-rifle.png" alt="Energy rifle" />
                    <span>Laser Gun</span>
                    <strong>400</strong>
                  </button>
                  <button type="button" data-shop="grenadeLauncher">
                    <img src="/assets/shop/grenade-launcher.png" alt="Grenade launcher" />
                    <span>Grenade Launcher</span>
                    <strong>500</strong>
                  </button>
                  <button type="button" data-shop="autoGrenadeLauncher">
                    <img src="/assets/shop/heavy-machine-gun.png" alt="Heavy machine gun" />
                    <span>Auto Grenade Launcher</span>
                    <strong>600</strong>
                  </button>
                  <button type="button" data-shop="c4">
                    <img src="/assets/shop/gate-keypad.png" alt="C4 explosive" />
                    <span>C4 Explosive</span>
                    <strong>700</strong>
                  </button>
                  <button type="button" data-shop="shotgun">
                    <img src="/assets/shop/pump-shotgun.png" alt="Pump shotgun" />
                    <span>Shotgun</span>
                    <strong>800</strong>
                  </button>
                  <button type="button" data-shop="guidedMissile">
                    <img src="/assets/shop/rocket-launcher.png" alt="Guided missile launcher" />
                    <span>Guided Missile</span>
                    <strong>1000</strong>
                  </button>
                  <button type="button" data-shop="tripwireGun">
                    <img src="/assets/shop/tripwire-gun.png" alt="Laser tripwire gun" />
                    <span>Laser Tripwire</span>
                    <strong>112800</strong>
                  </button>
                  <button type="button" data-shop="shield">
                    <img src="/assets/shop/riot-shield.png" alt="Riot shield" />
                    <span>Shield</span>
                    <strong>900</strong>
                  </button>
                </div>
              </section>
            </div>
          </div>
        </div>
      </section>

      <section class="touch">
        <div class="pad" id="aimPad" aria-label="Aim and look around"><span></span></div>
        <div class="touch-actions">
          <button id="aimBtn" type="button">Aim</button>
          <button id="fireBtn" type="button">Fire</button>
          <button id="mainMenuBtn" type="button">Main Menu</button>
          <button id="vehicleBtn" type="button">Enter / Drive</button>
          <button id="turretBtn" type="button">Turret</button>
        </div>
        <div class="pad" id="movePad" aria-label="Move forward, backward, left, and right"><span></span></div>
      </section>

      <section class="loadout" id="loadout" aria-label="Weapons"></section>
    </main>
    <script src="/game.js"></script>
  </body>
</html>

--- public/styles.css ---
:root {
  color-scheme: dark;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #171a1d;
  color: #f1f3ee;
}

* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  min-height: 100%;
  overflow-x: hidden;
}

body {
  background:
    linear-gradient(135deg, rgba(34, 92, 87, 0.28), transparent 40%),
    linear-gradient(315deg, rgba(150, 69, 39, 0.24), transparent 38%),
    #171a1d;
}

button,
input,
select {
  font: inherit;
}

.shell {
  width: min(1180px, 100vw);
  min-height: 100vh;
  margin: 0 auto;
  padding: 0 14px 14px;
  display: grid;
  grid-template-rows: auto minmax(0, 1fr) auto auto;
  gap: 12px;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 5;
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 12px;
  padding: 10px 0;
  background: rgba(23, 26, 29, 0.94);
  backdrop-filter: blur(6px);
}

h1 {
  margin: 0;
  font-size: clamp(1.35rem, 4vw, 2.3rem);
  line-height: 1;
}

p {
  margin: 5px 0 0;
  color: #b9c2bb;
}

.hud {
  display: flex;
  align-items: end;
  gap: 9px;
  flex-wrap: wrap;
  justify-content: flex-end;
}

label {
  display: grid;
  gap: 4px;
  color: #bac6bd;
  font-size: 0.78rem;
}

input,
select,
button {
  border: 1px solid rgba(255, 255, 255, 0.16);
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
  border-radius: 8px;
  padding: 10px 12px;
}

select option {
  background: #20241f;
}

button {
  cursor: pointer;
}

.stage {
  position: relative;
  min-height: 280px;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 8px;
  overflow: hidden;
  background: #222820;
  box-shadow: 0 18px 58px rgba(0, 0, 0, 0.46);
}

.stage::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    linear-gradient(rgba(255,255,255,.04), rgba(0,0,0,0) 18%),
    radial-gradient(circle at 50% 42%, rgba(255,255,255,0) 45%, rgba(0,0,0,.32) 100%);
  mix-blend-mode: soft-light;
}

.game-menu {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  padding: 18px;
  background: rgba(12, 14, 13, 0.78);
  backdrop-filter: blur(4px);
  z-index: 3;
}

.intro-cover {
  position: absolute;
  inset: 0;
  z-index: 6;
  display: grid;
  place-items: center;
  background:
    linear-gradient(rgba(4, 7, 8, 0.16), rgba(4, 7, 8, 0.42)),
    url("/assets/gun-duel-cover.png") center / cover no-repeat;
  opacity: 1;
  transition: opacity 700ms ease;
}

.intro-cover.leaving {
  opacity: 0;
  pointer-events: none;
}

.intro-cover[hidden] {
  display: none;
}

.intro-title {
  display: grid;
  justify-items: center;
  gap: 9px;
  padding: 24px 34px;
  text-align: center;
  text-shadow: 0 3px 18px #000, 0 1px 3px #000;
}

.intro-title span {
  color: #f0c35d;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0;
}

.intro-title h2 {
  font-size: clamp(2.2rem, 8vw, 5.8rem);
  line-height: 0.92;
  color: #fff;
}

.intro-title strong {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  color: #171a1d;
  background: #f0c35d;
}

.intro-active .touch,
.intro-active .loadout {
  visibility: hidden;
}

.game-menu[hidden] {
  display: none;
}

.menu-panel {
  width: min(760px, 100%);
  max-height: 100%;
  overflow: auto;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 8px;
  background: rgba(25, 29, 27, 0.95);
  padding: 18px;
  box-shadow: 0 22px 70px rgba(0, 0, 0, 0.34);
}

.menu-head {
  display: flex;
  justify-content: space-between;
  gap: 14px;
  align-items: start;
  margin-bottom: 16px;
}

h2,
h3 {
  margin: 0;
}

h2 {
  font-size: 1.9rem;
  line-height: 1;
}

.points-line strong {
  color: #f0c35d;
}

.record-line {
  display: flex;
  flex-wrap: wrap;
  gap: 6px 14px;
  margin-top: 7px;
  color: #b9c2bb;
  font-size: 0.78rem;
}

.record-line strong {
  color: #fff;
}

h3 {
  font-size: 0.9rem;
  color: #f0c35d;
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

.menu-grid section {
  min-width: 0;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 8px;
  padding: 12px;
  background: rgba(255, 255, 255, 0.055);
}

.menu-maps {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
  margin-top: 10px;
}

.shop-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
  margin-top: 10px;
}

.shop-list button {
  display: grid;
  grid-template-columns: 62px minmax(0, 1fr);
  grid-template-rows: auto 1fr;
  align-items: start;
  gap: 10px;
  text-align: left;
  background: rgba(45, 78, 67, 0.62);
  min-height: 72px;
  padding: 8px;
}

.shop-list button.owned {
  border-color: rgba(240, 195, 93, 0.65);
  background: rgba(87, 94, 58, 0.72);
}

.shop-list button.owned strong::after {
  content: " owned";
  color: #d9e0d6;
  font-weight: 600;
}

.shop-list img {
  grid-row: 1 / span 2;
  width: 62px;
  height: 54px;
  object-fit: contain;
  border-radius: 0;
  background: transparent;
}

.shop-list span {
  min-width: 0;
  font-size: 0.86rem;
  line-height: 1.05;
  align-self: start;
}

.shop-list strong {
  color: #f0c35d;
  font-size: 0.85rem;
  align-self: end;
}

.controls-list {
  margin: 10px 0 0;
  display: grid;
  gap: 7px;
}

.controls-list div {
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.controls-list dt {
  color: #b9c2bb;
}

.controls-list dd {
  margin: 0;
  color: #fff;
}

.join-link {
  overflow-wrap: anywhere;
}

.ai-setting {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid rgba(255, 255, 255, 0.12);
  cursor: pointer;
}

.ai-setting span {
  display: grid;
  gap: 2px;
}

.ai-setting strong {
  color: #fff;
}

.ai-setting small {
  color: #b9c2bb;
}

.ai-setting input {
  width: 24px;
  height: 24px;
  accent-color: #f0c35d;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  min-height: min(64vh, 780px);
  touch-action: none;
}

.toast {
  position: absolute;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 14px;
  border-radius: 8px;
  background: rgba(0, 0, 0, 0.72);
  color: #fff;
  pointer-events: none;
}

.loadout {
  display: grid;
  grid-template-columns: repeat(6, minmax(90px, 1fr));
  gap: 8px;
  overflow-x: auto;
  overscroll-behavior-x: contain;
}

.weapon {
  min-height: 76px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  background: transparent;
  padding: 8px;
  display: grid;
  gap: 5px;
  cursor: pointer;
  touch-action: manipulation;
}

.weapon.active {
  border-color: #f0c35d;
  background: rgba(240, 195, 93, 0.13);
}

.weapon.locked {
  position: relative;
  opacity: 0.48;
}

.weapon.locked::after {
  content: "LOCKED";
  position: absolute;
  top: 5px;
  right: 5px;
  padding: 2px 4px;
  border-radius: 4px;
  background: rgba(0, 0, 0, 0.78);
  color: #fff;
  font-size: 0.58rem;
  font-weight: 800;
}

.weapon canvas {
  width: 100%;
  min-height: 34px;
  height: 34px;
}

.weapon span {
  font-size: 0.76rem;
  color: #d9ddd8;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.touch {
  display: none;
  grid-template-columns: 108px minmax(150px, 1fr) 108px;
  align-items: center;
  gap: 14px;
}

.touch-actions {
  display: grid;
  grid-template-columns: repeat(3, minmax(58px, 1fr));
  gap: 7px;
}

.touch-actions button {
  min-height: 44px;
  padding: 7px;
  touch-action: manipulation;
}

#fireBtn {
  grid-row: span 2;
  min-height: 95px;
}

#aimBtn.active {
  border-color: #f0c35d;
  background: rgba(240, 195, 93, 0.2);
}

.pad,
#fireBtn {
  height: 108px;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.09);
  border: 1px solid rgba(255, 255, 255, 0.16);
  touch-action: none;
}

.pad {
  position: relative;
}

.pad span {
  position: absolute;
  width: 38px;
  height: 38px;
  left: 35px;
  top: 35px;
  border-radius: 50%;
  background: #e7eee4;
}

#fireBtn {
  color: #151515;
  background: #ffcb4d;
  font-weight: 800;
}

@media (max-width: 900px), (hover: none), (pointer: coarse) {
  .shell {
    padding: 0 8px 8px;
    gap: 8px;
  }

  .topbar {
    align-items: start;
    padding: 8px 0;
  }

  .loadout {
    grid-template-columns: none;
    grid-auto-flow: column;
    grid-auto-columns: 96px;
    position: sticky;
    bottom: 0;
    z-index: 4;
    padding: 6px 0 max(6px, env(safe-area-inset-bottom));
    background: rgba(23, 26, 29, 0.96);
    scroll-snap-type: x proximity;
  }

  .loadout .weapon {
    min-height: 68px;
    scroll-snap-align: start;
  }

  .loadout .weapon canvas {
    height: 30px;
    min-height: 30px;
  }

  .touch {
    display: grid;
  }

  .stage,
  canvas {
    min-height: min(52vh, 620px);
  }

  .topbar .hud label,
  #copyLink {
    display: none;
  }
}

@media (max-width: 520px) {
  .touch {
    grid-template-columns: 92px minmax(126px, 1fr) 92px;
    gap: 8px;
  }

  .pad,
  #fireBtn {
    height: 92px;
  }

  .pad span {
    left: 27px;
    top: 27px;
  }
}

--- public/game.js ---
const canvas = document.querySelector("#game");
const ctx = canvas.getContext("2d");
const statusEl = document.querySelector("#status");
const toastEl = document.querySelector("#toast");
const nameEl = document.querySelector("#name");
const loadoutEl = document.querySelector("#loadout");
const copyBtn = document.querySelector("#copyLink");
const mapSelect = document.querySelector("#mapSelect");
const menuBtn = document.querySelector("#menuBtn");
const gameMenu = document.querySelector("#gameMenu");
const closeMenu = document.querySelector("#closeMenu");
const menuCopy = document.querySelector("#menuCopy");
const joinLink = document.querySelector("#joinLink");
const vehicleBtn = document.querySelector("#vehicleBtn");
const menuPoints = document.querySelector("#menuPoints");
const recordGames = document.querySelector("#recordGames");
const recordWins = document.querySelector("#recordWins");
const recordPlayerKills = document.querySelector("#recordPlayerKills");
const recordMonsterKills = document.querySelector("#recordMonsterKills");
const aiToggle = document.querySelector("#aiToggle");
const modeDescription = document.querySelector("#modeDescription");
const introCover = document.querySelector("#introCover");
const introCountdown = document.querySelector("#introCountdown");

let socket;
let reconnectTimer = null;
// A duplicated browser tab can inherit sessionStorage. Keep this ID in memory so
// separate tabs never disconnect and respawn each other at the starting point.
const connectionId = globalThis.crypto?.randomUUID?.()
  || `${Date.now()}-${Math.random().toString(36).slice(2)}`;
const profileId = localStorage.getItem("arena-profile-id")
  || globalThis.crypto?.randomUUID?.()
  || `profile-${Date.now()}-${Math.random().toString(36).slice(2)}`;
localStorage.setItem("arena-profile-id", profileId);
let selectedMap = localStorage.getItem("arena-selected-map") || "warehouse";
if (![...mapSelect.options].some((option) => option.value === selectedMap)) selectedMap = "warehouse";
mapSelect.value = selectedMap;
let myId = null;
let world = null;
let weapons = [];
let keys = new Set();
let lookTurn = 0;
let lookPitch = 0;
let firing = false;
let aimLocked = false;
let aimOffset = { x: 0, y: 0 };
let touchMove = { x: 0, y: 0 };
let touchLook = { x: 0, y: 0 };
let viewAngle = null;
let toastTimer = null;
let lastTapBuildAt = 0;
let handledRoundEnd = null;
let pendingWeapon = null;
const weaponImages = new Map();

const baseFov = Math.PI / 3;
const aimedFov = Math.PI / 4.6;
const scopedFov = baseFov / 8;
const rays = 220;

function connect() {
  if (document.hidden) return;
  if (socket?.readyState === WebSocket.OPEN || socket?.readyState === WebSocket.CONNECTING) return;
  clearTimeout(reconnectTimer);
  const nextSocket = new WebSocket(`${location.protocol === "https:" ? "wss" : "ws"}://${location.host}?client=${encodeURIComponent(connectionId)}&profile=${encodeURIComponent(profileId)}&map=${encodeURIComponent(selectedMap)}`);
  socket = nextSocket;
  nextSocket.addEventListener("open", () => statusEl.textContent = "Connected. Share this page with another device.");
  nextSocket.addEventListener("close", () => {
    if (socket !== nextSocket) return;
    statusEl.textContent = "Disconnected. Reconnecting...";
    if (!document.hidden) reconnectTimer = setTimeout(connect, 900);
  });
  nextSocket.addEventListener("message", (event) => {
    if (socket !== nextSocket) return;
    const msg = JSON.parse(event.data);
    if (msg.type === "welcome") {
      myId = msg.id;
      weapons = msg.weapons;
      pendingWeapon = null;
      preloadWeaponImages();
      world = msg.world;
      selectedMap = world.map;
      localStorage.setItem("arena-selected-map", selectedMap);
      const me = world.players?.find((p) => p.id === myId);
      viewAngle = me?.angle ?? null;
      if (me?.name) nameEl.value = me.name;
      drawLoadout();
    }
    if (msg.type === "state") {
      world = msg.world;
      reconcilePendingWeapon();
    }
    if (msg.type === "weaponSelected") {
      pendingWeapon = null;
      const me = world?.players?.find((p) => p.id === myId);
      if (me) {
        me.weapon = msg.weapon;
        updateActiveWeapon(me);
      }
    }
    if (msg.type === "weaponRejected") {
      pendingWeapon = null;
      const me = world?.players?.find((p) => p.id === myId);
      if (me) updateActiveWeapon(me);
    }
    if (msg.type === "toast") showToast(msg.message);
    if (world?.map && mapSelect.value !== world.map) mapSelect.value = world.map;
    updateMenuPoints();
    handleAutomaticMenu();
  });
}

function handleAutomaticMenu() {
  const me = world?.players?.find((p) => p.id === myId);
  if (!me) return;
  const result = world.roundResult;
  const reason = result?.type || (me.eliminated ? "eliminated" : null);
  if (!reason) return;
  const key = `${world.roundId || 0}:${reason}:${result?.winnerId || myId}`;
  if (handledRoundEnd === key) return;
  handledRoundEnd = key;
  firing = false;
  keys.clear();
  setMenu(true);
  if (reason === "fort-held") showToast("Fort held. Returning to the main menu.");
  else if (reason === "last-survivor") showToast(`${result.winnerName || "The last player"} survived. Returning to the main menu.`);
  else showToast("You are out of respawns. Returning to the main menu.");
}

function reconcilePendingWeapon() {
  if (!pendingWeapon || !world || !myId) return;
  const me = world.players?.find((p) => p.id === myId);
  if (!me) return;
  if (me.weapon === pendingWeapon.id) {
    pendingWeapon = null;
    return;
  }
  me.weapon = pendingWeapon.id;
  updateActiveWeapon(me);
}

function setMenu(open) {
  gameMenu.hidden = !open;
  if (open) {
    firing = false;
    lookTurn = 0;
    updateMenuPoints();
  }
}

function joinMap(mapId) {
  if (![...mapSelect.options].some((option) => option.value === mapId)) return;
  selectedMap = mapId;
  localStorage.setItem("arena-selected-map", selectedMap);
  mapSelect.value = selectedMap;
  myId = null;
  world = null;
  pendingWeapon = null;
  statusEl.textContent = `Joining ${mapSelect.selectedOptions[0]?.textContent || "map"}...`;
  setMenu(false);
  clearTimeout(reconnectTimer);
  const previousSocket = socket;
  socket = null;
  if (previousSocket && previousSocket.readyState < WebSocket.CLOSING) previousSocket.close();
  connect();
}

function updateMenuPoints() {
  if (!menuPoints || !world || !myId) return;
  const me = world.players?.find((p) => p.id === myId);
  menuPoints.textContent = String(me?.score ?? 0);
  recordGames.textContent = String(me?.record?.gamesPlayed ?? 0);
  recordWins.textContent = String(me?.record?.wins ?? 0);
  recordPlayerKills.textContent = String(me?.record?.playerKills ?? 0);
  recordMonsterKills.textContent = String(me?.record?.monsterKills ?? 0);
  aiToggle.checked = Boolean(world.aiEnabled);
  modeDescription.textContent = world.mode === "duel"
    ? `1v1 duel (${world.humanPlayerCount}/${world.humanPlayerCapacity})`
    : `${world.maps?.[world.map]?.name || "Multiplayer"} (${world.humanPlayerCount}/${world.humanPlayerCapacity} players)`;
  for (const button of gameMenu.querySelectorAll("[data-shop]")) {
    const owned = Boolean(me?.inventory?.includes(button.dataset.shop));
    button.classList.toggle("owned", owned);
  }
  updateActionButton(me);
}

function updateActionButton(me) {
  if (!vehicleBtn) return;
  if (!world || !me) {
    vehicleBtn.textContent = "Enter / Drive";
    return;
  }
  if (world.map === "island") {
    if (me.tankId) {
      vehicleBtn.textContent = "Exit";
      return;
    }
    const nearVehicle = (world.tanks || []).some((tank) => tank.hp > 0 && Math.hypot(tank.x - me.x, tank.y - me.y) < 82);
    if (nearVehicle) {
      vehicleBtn.textContent = "Drive";
      return;
    }
    const nearHouse = (world.features?.floors || []).some((spot) => Math.hypot(spot.x - me.x, spot.y - me.y) < 92);
    vehicleBtn.textContent = nearHouse ? (me.floor === 2 ? "Go Down" : "Go Up") : "Enter / Drive";
    return;
  }
  vehicleBtn.textContent = me.tankId ? "Exit Tank" : "Tank";
}

function currentInviteLink() {
  return location.origin;
}

function showToast(text) {
  toastEl.textContent = text;
  toastEl.hidden = false;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toastEl.hidden = true, 1500);
}

function sendInput() {
  if (!socket || socket.readyState !== WebSocket.OPEN) return;
  const me = world?.players?.find((p) => p.id === myId);
  const touchLookSpeed = isScoped(me) ? 0.36 : isAiming() ? 0.68 : 1;
  if (Math.abs(touchLook.y) > 0.04) {
    lookPitch = Math.max(
      -canvas.clientHeight * 0.3,
      Math.min(canvas.clientHeight * 0.3, lookPitch - touchLook.y * 8 * touchLookSpeed),
    );
  }
  const keyboard = {
    x: (keys.has("KeyD") ? 1 : 0) - (keys.has("KeyA") ? 1 : 0),
    y: (keys.has("KeyW") || keys.has("ArrowUp") ? 1 : 0) - (keys.has("KeyS") || keys.has("ArrowDown") ? 1 : 0),
    turn: (keys.has("ArrowRight") ? 1 : 0) - (keys.has("ArrowLeft") ? 1 : 0),
  };
  const turnInput = Math.abs(touchLook.x) > 0.05
    ? touchLook.x * touchLookSpeed
    : Math.max(-1, Math.min(1, keyboard.turn + lookTurn));
  if (viewAngle == null) viewAngle = me?.angle ?? 0;
  viewAngle += turnInput * (me?.parachuting ? 0.082 : 0.065);
  viewAngle = Math.atan2(Math.sin(viewAngle), Math.cos(viewAngle));
  socket.send(JSON.stringify({
    type: "input",
    x: Math.abs(touchMove.x) > 0.05 ? touchMove.x : keyboard.x,
    y: Math.abs(touchMove.y) > 0.05 ? -touchMove.y : keyboard.y,
    turn: turnInput,
    viewAngle,
    fire: firing || keys.has("Space"),
    aim: isAiming(),
    aimAngle: 0,
  }));
  // Mouse movement is a per-frame impulse. Touch and arrow controls remain held.
  lookTurn = 0;
}

function draw() {
  requestAnimationFrame(draw);
  if (!world) return;
  resizeCanvas();
  const me = world.players.find((p) => p.id === myId);
  updateActionButton(me);
  if (!me) {
    drawSpectator();
    statusEl.textContent = "Spectating. This room already has two duelists.";
    return;
  }

  const guidedShot = guidedCameraShot(me);
  const camera = guidedShot ? {
    ...me,
    x: guidedShot.x,
    y: guidedShot.y,
    angle: guidedShot.angle ?? Math.atan2(guidedShot.vy, guidedShot.vx),
  } : me;

  drawSkyFloor();
  const fov = guidedShot ? baseFov / 1.15 : currentFov(me);
  const depths = drawWalls(camera, fov);
  drawMapDetails(camera, depths);
  drawBulletHoles(camera, depths);
  drawPickups(camera, depths);
  drawSupplyDrops(camera, depths);
  drawPlacedC4(camera, depths);
  drawTripwires(camera, depths);
  drawTanks(camera, depths);
  drawMachineGuns(camera, depths);
  drawMonsters(camera, depths);
  drawPlayers(camera, depths);
  drawHumanPlayerIndicator(camera);
  drawExplosions(camera, depths);
  drawSmoke(camera, depths);
  drawDepthAtmosphere();
  if (guidedShot) drawMissileOverlay(guidedShot);
  if (!guidedShot && me.parachuting) drawParachuteOverlay(me);
  const offset = isAiming() ? aimOffset : { x: 0, y: 0 };
  if (guidedShot) {
    // The missile overlay already supplies the centered camera reticle.
  } else if (me.tankId && isAiming()) {
    drawTankSight(offset);
  } else if (me.machineGunId && isAiming()) {
    drawMachineGunSight(offset);
  } else if (isScoped(me)) {
    drawScopeOverlay(offset);
  } else {
    drawCrosshair(offset);
    if (me.weapon) drawHeldWeapon(weapon(me.weapon), firing || keys.has("Space"), isAiming(), offset);
  }
  drawMiniMap(camera);
  drawStartBanner();
  drawFortWinBanner();
  drawIslandBanner();
  drawGateBanner();
  drawBuildPhaseBanner();
  if (world.map === "fort") drawMinecraftHud(me);

  const opponent = world.players.find((p) => p.id !== myId && !p.bot);
  const duelScore = opponent ? `${me.score} - ${opponent.score}` : `${me.score} - waiting`;
  const modeLabel = world.mode === "fort-defense"
    ? "Fort Defense"
    : world.mode === "island-survival"
      ? "Island Survival"
      : "1v1 Duel";
  const score = world.mode === "duel" ? ` ${duelScore}` : ` | Points ${me.score}`;
  const lifeText = me.eliminated ? "Eliminated" : `Health ${me.hp} | Respawns ${me.respawnsLeft}`;
  const kitText = world.map === "fort" ? " | Castle defenses ready" : "";
  const islandText = world.map === "island" && world.gameStarted
    ? world.islandDropLeft > 0
      ? ` | Parachuting ${world.islandDropLeft}s | Alt ${me.altitude || 0}`
      : ` | ${me.floor === 2 ? "2F" : "1F"} | Circle ${Math.round(world.safetyCircle?.radius || 0)} | Shrinks in ${world.safetyCircle?.nextShrinkLeft || 0}s${me.circleGraceLeft ? ` | Safe in ${me.circleGraceLeft}s` : ""}`
    : "";
  const phaseText = !world.gameStarted ? " | Preparing round" : world.fortWinLeft > 0 ? ` | Win in ${world.fortWinLeft}s` : world.gateClosedLeft > 0 ? ` | Gate opens in ${world.gateClosedLeft}s` : world.map !== "fort" && world.map !== "island" && world.buildPhaseLeft > 0 ? ` | Build time ${world.buildPhaseLeft}s | No attacking` : "";
  const vehicleText = guidedShot ? " | Guiding missile" : me.machineGunId ? " | Heavy gun" : me.tankId ? (world.map === "island" ? " | Driving vehicle" : " | Driving tank") : world.map === "island" ? " | T vehicle" : " | T tank | Y heavy gun";
  statusEl.textContent = `${me.name} | ${modeLabel}${score} | ${me.weapon ? weapon(me.weapon).name : "Unarmed"} | ${lifeText}${kitText}${vehicleText}${islandText}${phaseText}`;
  statusEl.dataset.playerX = String(Math.round(me.x));
  statusEl.dataset.playerY = String(Math.round(me.y));
  statusEl.dataset.playerId = me.id.slice(0, 8);
  statusEl.dataset.playerAngle = me.angle.toFixed(3);
  statusEl.dataset.lookPitch = String(Math.round(lookPitch));
  updateActiveWeapon(me);
}

function guidedCameraShot(me) {
  return world.shots?.find((shot) => shot.guided && shot.owner === me.id) || null;
}

function drawMissileOverlay(shot) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const x = w / 2;
  const y = aimCenterY();
  const r = Math.min(w, h) * 0.34;
  ctx.save();
  ctx.fillStyle = "rgba(0,0,0,.9)";
  ctx.beginPath();
  ctx.rect(0, 0, w, h);
  ctx.arc(x, y, r * 0.82, 0, Math.PI * 2, true);
  ctx.fill();

  ctx.strokeStyle = "#030404";
  ctx.lineWidth = Math.max(26, r * 0.2);
  ctx.beginPath();
  ctx.arc(x, y, r * 0.91, 0, Math.PI * 2);
  ctx.stroke();
  ctx.strokeStyle = "rgba(112,120,119,.72)";
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.arc(x, y, r * 1.02, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(20,22,21,.92)";
  ctx.lineWidth = 1.5;
  ctx.beginPath();
  ctx.moveTo(x - r * 0.65, y);
  ctx.lineTo(x - r * 0.06, y);
  ctx.moveTo(x + r * 0.06, y);
  ctx.lineTo(x + r * 0.65, y);
  ctx.moveTo(x, y - r * 0.65);
  ctx.lineTo(x, y - r * 0.06);
  ctx.moveTo(x, y + r * 0.06);
  ctx.lineTo(x, y + r * 0.65);
  ctx.stroke();
  ctx.beginPath();
  ctx.arc(x, y, r * 0.035, 0, Math.PI * 2);
  ctx.stroke();

  ctx.fillStyle = "rgba(8,10,8,.58)";
  roundRect(w / 2 - 116, h - 112, 232, 52, 8);
  ctx.fill();
  ctx.fillStyle = "#e8f0d9";
  ctx.font = "700 14px system-ui";
  ctx.textAlign = "center";
  ctx.fillText(`MISSILE VIEW  ALT ${Math.round(shot.altitude || 0)}`, w / 2, h - 82);
  ctx.font = "12px system-ui";
  ctx.fillText("Mouse turns | forward climbs | back dives", w / 2, h - 64);
  ctx.restore();
}

function drawStartBanner() {
  if (world.gameStarted) return;
  const w = canvas.clientWidth;
  ctx.save();
  ctx.textAlign = "center";
  ctx.fillStyle = "rgba(15,18,16,.78)";
  roundRect(w / 2 - 160, 74, 320, 62, 10);
  ctx.fill();
  ctx.fillStyle = "#f3f0df";
  ctx.font = "700 24px system-ui";
  ctx.fillText("Preparing round", w / 2, 101);
  ctx.font = "13px system-ui";
  ctx.fillText(world?.map === "fort" ? "Defenses are already on the battlements" : world?.map === "island" ? "Drop from the plane, then find weapons" : "Then everyone gets 2 minutes to build", w / 2, 123);
  ctx.restore();
}

function drawBuildPhaseBanner() {
  if (!world.buildPhaseLeft) return;
  const w = canvas.clientWidth;
  ctx.save();
  ctx.textAlign = "center";
  ctx.fillStyle = "rgba(15,18,16,.72)";
  roundRect(w / 2 - 165, 74, 330, 62, 10);
  ctx.fill();
  ctx.fillStyle = "#f3f0df";
  ctx.font = "700 24px system-ui";
  ctx.fillText(`Build time: ${world.buildPhaseLeft}s`, w / 2, 100);
  ctx.font = "13px system-ui";
  ctx.fillText(world.map === "fort" ? "Castle defenses are already built" : "No attacking until the countdown ends", w / 2, 123);
  ctx.restore();
}

function drawGateBanner() {
  if (!world.gateClosedLeft) return;
  const w = canvas.clientWidth;
  ctx.save();
  ctx.textAlign = "center";
  ctx.fillStyle = "rgba(17,20,18,.76)";
  roundRect(w / 2 - 175, 74, 350, 62, 10);
  ctx.fill();
  ctx.fillStyle = "#f3f0df";
  ctx.font = "700 23px system-ui";
  ctx.fillText(`Gate sealed: ${world.gateClosedLeft}s`, w / 2, 100);
  ctx.font = "13px system-ui";
  ctx.fillText("Monsters are held outside the fort", w / 2, 123);
  ctx.restore();
}

function drawFortWinBanner() {
  if (!world.fortWinLeft || world.map !== "fort") return;
  const w = canvas.clientWidth;
  ctx.save();
  ctx.textAlign = "center";
  ctx.fillStyle = "rgba(17,20,18,.62)";
  roundRect(w / 2 - 150, 142, 300, 44, 10);
  ctx.fill();
  ctx.fillStyle = "#f3f0df";
  ctx.font = "700 18px system-ui";
  ctx.fillText(`Hold the fort: ${world.fortWinLeft}s`, w / 2, 170);
  ctx.restore();
}

function drawIslandBanner() {
  if (world.map !== "island" || !world.gameStarted) return;
  const me = world.players.find((p) => p.id === myId);
  const w = canvas.clientWidth;
  const text = world.islandDropLeft > 0
    ? `Parachuting: ${world.islandDropLeft}s | altitude ${me?.altitude || 0} | steer to land`
    : `Safety circle: ${Math.round(world.safetyCircle?.radius || 0)} | shrinks in ${world.safetyCircle?.nextShrinkLeft || 0}s${me?.circleGraceLeft ? ` | get inside: ${me.circleGraceLeft}s` : ""}`;
  ctx.save();
  ctx.textAlign = "center";
  ctx.fillStyle = "rgba(17,20,18,.68)";
  roundRect(w / 2 - 245, 142, 490, 44, 10);
  ctx.fill();
  ctx.fillStyle = world.islandDropLeft > 0 ? "#f3f0df" : "#f0c35d";
  ctx.font = "700 18px system-ui";
  ctx.fillText(text, w / 2, 170);
  ctx.restore();
}

function drawParachuteOverlay(me) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  ctx.save();
  ctx.strokeStyle = "rgba(245,245,235,.72)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(w * 0.28, h * 0.05);
  ctx.lineTo(w * 0.42, h * 0.28);
  ctx.moveTo(w * 0.72, h * 0.05);
  ctx.lineTo(w * 0.58, h * 0.28);
  ctx.stroke();
  ctx.fillStyle = "rgba(245,245,235,.82)";
  ctx.beginPath();
  ctx.ellipse(w * 0.5, h * 0.02, w * 0.28, h * 0.1, 0, 0, Math.PI);
  ctx.fill();
  ctx.fillStyle = "rgba(20,20,20,.42)";
  ctx.beginPath();
  ctx.ellipse(w * 0.5, h * 0.92, w * 0.18, h * 0.035, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = "#f3f0df";
  ctx.font = "700 15px system-ui";
  ctx.textAlign = "center";
  ctx.fillText(`ALT ${me.altitude || 0}`, w / 2, h * 0.12);
  ctx.restore();
}

function resizeCanvas() {
  const dpr = window.devicePixelRatio || 1;
  const w = Math.floor(canvas.clientWidth * dpr);
  const h = Math.floor(canvas.clientHeight * dpr);
  if (canvas.width !== w || canvas.height !== h) {
    canvas.width = w;
    canvas.height = h;
  }
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}

function drawSkyFloor() {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  if (world.map === "fort") {
    drawMinecraftFortRoom(w, h);
    return;
  }
  const colors = world.maps?.[world.map]?.colors || {
    sky: "#2c3338",
    horizon: "#7f8580",
    floor: "#343a34",
    farFloor: "#1d211f",
  };
  const horizonY = screenCenterY();
  const sky = ctx.createLinearGradient(0, 0, 0, horizonY);
  sky.addColorStop(0, colors.sky);
  sky.addColorStop(1, colors.horizon);
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, w, horizonY);
  const floor = ctx.createLinearGradient(0, horizonY, 0, h);
  floor.addColorStop(0, colors.floor);
  floor.addColorStop(1, colors.farFloor);
  ctx.fillStyle = floor;
  ctx.fillRect(0, horizonY, w, h - horizonY);
  drawGroundPerspective(w, h, horizonY);
  if (world.map === "rooftops") drawRooftopSkyline(w, h);
  if (world.map === "desert") drawDesertBackdrop(w, h);
  if (world.map === "warehouse") drawWarehouseCeiling(w, h);
  if (world.map === "forest") drawRainforestBackdrop(w, h);
  if (world.map === "island") drawIslandBackdrop(w, h);
  if (world.map === "fort") drawFortBackdrop(w, h);
}

function drawIslandBackdrop(w, h) {
  const horizonY = screenCenterY();
  ctx.save();
  ctx.fillStyle = "rgba(46,136,156,.34)";
  ctx.fillRect(0, horizonY - h * 0.02, w, h * 0.52);
  ctx.strokeStyle = "rgba(230,250,255,.3)";
  ctx.lineWidth = 2;
  for (let i = 0; i < 8; i++) {
    const y = horizonY + 20 + i * 34;
    ctx.beginPath();
    for (let x = 0; x <= w; x += 60) {
      const yy = y + Math.sin(x * 0.025 + i) * 5;
      if (x === 0) ctx.moveTo(x, yy);
      else ctx.lineTo(x, yy);
    }
    ctx.stroke();
  }
  ctx.fillStyle = "rgba(214,188,120,.34)";
  ctx.beginPath();
  ctx.ellipse(w * 0.5, horizonY + h * 0.18, w * 0.58, h * 0.16, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function drawGroundPerspective(w, h, horizonY) {
  ctx.save();
  ctx.globalAlpha = 0.3;
  ctx.strokeStyle = "rgba(15,18,14,.42)";
  for (let i = 1; i < 18; i++) {
    const t = i / 18;
    const y = horizonY + (h - horizonY) * Math.pow(t, 1.85);
    ctx.lineWidth = Math.max(1, 3 * t);
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(w, y);
    ctx.stroke();
  }
  ctx.globalAlpha = 0.22;
  for (let i = -9; i <= 9; i++) {
    const x = w / 2 + i * 74;
    ctx.beginPath();
    ctx.moveTo(w / 2, horizonY);
    ctx.lineTo(x, h);
    ctx.stroke();
  }
  ctx.restore();
}

function drawDepthAtmosphere() {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const horizonY = screenCenterY();
  ctx.save();
  const haze = ctx.createLinearGradient(0, horizonY - h * 0.16, 0, horizonY + h * 0.18);
  haze.addColorStop(0, "rgba(230,236,220,.08)");
  haze.addColorStop(0.5, "rgba(230,236,220,.035)");
  haze.addColorStop(1, "rgba(0,0,0,0)");
  ctx.fillStyle = haze;
  ctx.fillRect(0, 0, w, h);
  const vignette = ctx.createRadialGradient(w / 2, h * 0.48, h * 0.08, w / 2, h * 0.48, h * 0.78);
  vignette.addColorStop(0, "rgba(0,0,0,0)");
  vignette.addColorStop(0.72, "rgba(0,0,0,.08)");
  vignette.addColorStop(1, "rgba(0,0,0,.42)");
  ctx.fillStyle = vignette;
  ctx.fillRect(0, 0, w, h);
  ctx.restore();
}

function screenCenterY() {
  const limit = canvas.clientHeight * 0.3;
  return canvas.clientHeight / 2 + Math.max(-limit, Math.min(limit, lookPitch));
}

function aimCenterY() {
  return canvas.clientHeight / 2;
}

function projectY(offset = 0) {
  return screenCenterY() + offset;
}

function currentFov(me) {
  if (me?.tankId && isAiming()) return scopedFov;
  if (me?.machineGunId && isAiming()) return Math.PI / 5.4;
  if (isScoped(me)) return scopedFov;
  return isAiming() ? aimedFov : baseFov;
}

function isAiming() {
  return aimLocked || keys.has("KeyQ");
}

function updateAimOffset(e) {
  const rect = canvas.getBoundingClientRect();
  const maxX = rect.width * 0.28;
  const maxY = rect.height * 0.22;
  const x = e.clientX - rect.left - rect.width / 2;
  const y = e.clientY - rect.top - rect.height / 2;
  aimOffset = {
    x: Math.max(-maxX, Math.min(maxX, x)),
    y: Math.max(-maxY, Math.min(maxY, y)),
  };
}

function updateMouseLook(dx, dy) {
  const me = world?.players?.find((p) => p.id === myId);
  const scopedSlow = isScoped(me) ? 0.32 : 1;
  lookTurn = Math.max(-1, Math.min(1, (dx / 10) * scopedSlow));
  lookPitch = Math.max(-canvas.clientHeight * 0.3, Math.min(canvas.clientHeight * 0.3, lookPitch - dy * 1.4 * scopedSlow));
}

function isScoped(me) {
  return weapon(me.weapon).id === "longshot" && isAiming();
}

function drawWalls(me, fov) {
  const depths = [];
  const columnW = canvas.clientWidth / rays + 1;
  const wallColor = world.maps?.[world.map]?.colors?.wall || [96, 101, 94];
  const centerY = screenCenterY();
  for (let i = 0; i < rays; i++) {
    const rayAngle = me.angle - fov / 2 + (i / (rays - 1)) * fov;
    const hit = castRay(me.x, me.y, rayAngle);
    const corrected = hit.dist * Math.cos(rayAngle - me.angle);
    depths[i] = corrected;
    const height = Math.min(canvas.clientHeight * 1.45, (47000 / Math.max(corrected, 1)));
    const sideShade = Math.abs(Math.sin(rayAngle)) > Math.abs(Math.cos(rayAngle)) ? 0.88 : 1;
    const fog = Math.max(0, Math.min(1, corrected / 1300));
    const shade = Math.max(42, (190 - corrected * 0.12) * sideShade);
    const topY = centerY - height / 2;
    const wallX = i * columnW;
    if (world.map === "fort" && hit.wall?.kind === "moat") {
      const water = Math.max(42, 142 - corrected * 0.1);
      ctx.fillStyle = `rgb(${Math.max(18, water * 0.28)}, ${Math.max(45, water * 0.58)}, ${Math.max(72, water)})`;
    } else if (world.map === "fort") {
      const base = Math.max(42, 150 - corrected * 0.12);
      const chip = stoneChip(hit.x, hit.y, i);
      const v = Math.max(34, Math.min(150, base + chip));
      ctx.fillStyle = `rgb(${v}, ${v}, ${Math.max(30, v - 5)})`;
    } else {
      const grain = surfaceNoise(hit.x, hit.y, i) * 18 - 9;
      ctx.fillStyle = `rgb(${clampColor((wallColor[0] * shade) / 150 + grain)}, ${clampColor((wallColor[1] * shade) / 150 + grain)}, ${clampColor((wallColor[2] * shade) / 150 + grain)})`;
    }
    ctx.fillRect(wallX, topY, columnW, height);
    const light = ctx.createLinearGradient(0, topY, 0, topY + height);
    light.addColorStop(0, `rgba(255,255,230,${0.08 * (1 - fog)})`);
    light.addColorStop(0.52, "rgba(0,0,0,0)");
    light.addColorStop(1, `rgba(0,0,0,${0.28 + fog * 0.18})`);
    ctx.fillStyle = light;
    ctx.fillRect(wallX, topY, columnW, height);
    if (i % (world.map === "fort" ? 7 : 6) === 0) {
      ctx.fillStyle = world.map === "fort" ? "rgba(0,0,0,.2)" : "rgba(255,255,255,.08)";
      ctx.fillRect(wallX, topY, 1, height);
    }
    if (world.map === "fort" && i % 9 === 0 && hit.wall?.kind !== "moat") {
      ctx.fillStyle = "rgba(30,28,24,.28)";
      const mortarY = topY + (Math.abs(Math.floor(hit.y / 34) % 6) / 6) * height;
      ctx.fillRect(wallX, mortarY, columnW + 1, Math.max(1, height * 0.015));
    }
  }
  return depths;
}

function surfaceNoise(x, y, seed) {
  const n = Math.sin(x * 12.9898 + y * 78.233 + seed * 3.17) * 43758.5453;
  return n - Math.floor(n);
}

function stoneChip(x, y, seed) {
  return Math.floor(surfaceNoise(Math.floor(x / 18), Math.floor(y / 18), seed) * 34) - 17;
}

function clampColor(v) {
  return Math.max(0, Math.min(255, Math.round(v)));
}

function castRay(x, y, angle) {
  const dx = Math.cos(angle);
  const dy = Math.sin(angle);
  for (let d = 4; d < 1400; d += 4) {
    const px = x + dx * d;
    const py = y + dy * d;
    const wall = world.walls.find((item) => inside(px, py, item));
    if (px < 0 || py < 0 || px > world.width || py > world.height || wall) {
      return { dist: d, x: px, y: py, wall };
    }
  }
  return { dist: 1400, x: x + dx * 1400, y: y + dy * 1400 };
}

function inside(x, y, r) {
  return x >= r.x && x <= r.x + r.w && y >= r.y && y <= r.y + r.h;
}

function drawRooftopSkyline(w, h) {
  ctx.save();
  ctx.globalAlpha = 0.38;
  ctx.fillStyle = "#2f3a3f";
  for (let i = 0; i < 11; i++) {
    const bw = 44 + (i % 4) * 18;
    const bh = 90 + (i % 5) * 26;
    const x = i * 86 - 24;
    const y = h * 0.5 - bh;
    ctx.fillRect(x, y, bw, bh);
    ctx.fillStyle = "rgba(230,235,220,.22)";
    for (let wy = y + 18; wy < h * 0.5 - 10; wy += 20) {
      for (let wx = x + 10; wx < x + bw - 8; wx += 16) ctx.fillRect(wx, wy, 5, 8);
    }
    ctx.fillStyle = "#2f3a3f";
  }
  ctx.restore();
}

function drawDesertBackdrop(w, h) {
  ctx.save();
  ctx.fillStyle = "rgba(196,156,88,.7)";
  ctx.beginPath();
  ctx.moveTo(0, h * 0.45);
  for (let x = 0; x <= w; x += 80) {
    ctx.lineTo(x, h * (0.42 + Math.sin(x * 0.018) * 0.035));
  }
  ctx.lineTo(w, h * 0.5);
  ctx.lineTo(0, h * 0.5);
  ctx.closePath();
  ctx.fill();
  ctx.fillStyle = "rgba(226,190,112,.55)";
  ctx.beginPath();
  ctx.moveTo(0, h * 0.48);
  for (let x = 0; x <= w; x += 72) {
    ctx.lineTo(x, h * (0.46 + Math.cos(x * 0.015) * 0.025));
  }
  ctx.lineTo(w, h * 0.5);
  ctx.lineTo(0, h * 0.5);
  ctx.closePath();
  ctx.fill();
  ctx.restore();
}

function drawWarehouseCeiling(w, h) {
  ctx.save();
  ctx.fillStyle = "rgba(208,198,178,.5)";
  ctx.fillRect(0, 0, w, h * 0.25);
  ctx.strokeStyle = "rgba(75,70,60,.6)";
  ctx.lineWidth = 2;
  for (let x = -80; x < w + 120; x += 100) {
    ctx.beginPath();
    ctx.moveTo(x, 0);
    ctx.lineTo(x + 150, h * 0.42);
    ctx.stroke();
  }
  ctx.strokeStyle = "rgba(45,45,40,.65)";
  for (let y = 24; y < h * 0.28; y += 38) {
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(w, y + 16);
    ctx.stroke();
  }
  ctx.restore();
}

function drawRainforestBackdrop(w, h) {
  ctx.save();
  ctx.globalAlpha = 0.85;
  ctx.fillStyle = "rgba(22,72,35,.7)";
  for (let i = 0; i < 18; i++) {
    const x = (i * 73) % (w + 80) - 40;
    const top = h * (0.12 + (i % 5) * 0.035);
    ctx.fillRect(x, top, 12 + (i % 4) * 6, h * 0.45);
    ctx.beginPath();
    ctx.arc(x + 10, top, 46 + (i % 6) * 10, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.strokeStyle = "rgba(63,45,29,.65)";
  ctx.lineWidth = 5;
  for (let i = 0; i < 9; i++) {
    ctx.beginPath();
    const y = h * (0.15 + i * 0.028);
    ctx.moveTo(i * 120 - 80, y + 60);
    ctx.bezierCurveTo(i * 120 + 70, y - 40, i * 120 + 170, y + 80, i * 120 + 300, y - 20);
    ctx.stroke();
  }
  ctx.restore();
}

function drawFortBackdrop(w, h) {
  ctx.save();
  const top = h * 0.34;
  const bottom = h * 0.5;
  ctx.globalAlpha = 0.55;
  ctx.fillStyle = "#77766c";
  ctx.fillRect(0, top, w, bottom - top);
  ctx.fillStyle = "#87867d";
  const merlonW = Math.max(34, w / 18);
  for (let x = -merlonW * 0.5; x < w + merlonW; x += merlonW * 1.25) {
    ctx.fillRect(x, top - h * 0.07, merlonW * 0.72, h * 0.09);
    ctx.fillStyle = "#6c6b64";
    ctx.fillRect(x + merlonW * 0.08, top - h * 0.065, merlonW * 0.56, h * 0.018);
    ctx.fillStyle = "#87867d";
  }
  ctx.strokeStyle = "rgba(35,34,30,.4)";
  ctx.lineWidth = 1;
  for (let y = top + 12; y < bottom; y += 24) {
    ctx.beginPath();
    ctx.moveTo(0, y);
    ctx.lineTo(w, y);
    ctx.stroke();
    for (let x = (Math.floor(y) % 48) - 48; x < w; x += 72) {
      ctx.beginPath();
      ctx.moveTo(x, y - 22);
      ctx.lineTo(x, y);
      ctx.stroke();
    }
  }
  ctx.fillStyle = "rgba(52,50,45,.35)";
  ctx.fillRect(0, bottom - h * 0.018, w, h * 0.035);
  ctx.restore();
}

function drawMinecraftFortRoom(w, h) {
  ctx.save();
  const horizonY = screenCenterY();
  const sky = ctx.createLinearGradient(0, 0, 0, horizonY);
  sky.addColorStop(0, "#9ed0ec");
  sky.addColorStop(1, "#e8efe8");
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, w, horizonY);
  drawFortBackdrop(w, h);
  const grass = ctx.createLinearGradient(0, horizonY, 0, h);
  grass.addColorStop(0, "#6d9651");
  grass.addColorStop(1, "#315b2d");
  ctx.fillStyle = grass;
  ctx.fillRect(0, horizonY, w, h - horizonY);
  drawPixelNoise(0, horizonY, w, h - horizonY, 42, ["rgba(36,86,38,.22)", "rgba(106,146,73,.18)", "rgba(21,55,31,.18)"]);
  const voidGlow = ctx.createRadialGradient(w / 2, horizonY + h * 0.18, 10, w / 2, horizonY + h * 0.18, w * 0.42);
  voidGlow.addColorStop(0, "rgba(20,7,35,.72)");
  voidGlow.addColorStop(0.58, "rgba(51,21,77,.36)");
  voidGlow.addColorStop(1, "rgba(51,21,77,0)");
  ctx.fillStyle = voidGlow;
  ctx.fillRect(0, horizonY - h * 0.1, w, h * 0.58);
  ctx.fillStyle = "rgba(35,24,44,.5)";
  ctx.fillRect(0, horizonY - h * 0.012, w, h * 0.03);
  ctx.restore();
}

function drawPixelNoise(x, y, w, h, size, colors) {
  for (let py = y; py < y + h; py += size) {
    for (let px = x; px < x + w; px += size) {
      const pick = Math.abs(Math.floor(px * 3 + py * 5)) % colors.length;
      ctx.fillStyle = colors[pick];
      ctx.fillRect(px, py, size + 1, size + 1);
    }
  }
}

function drawMapDetails(me, depths) {
  if (!world.features) return;
  const fov = currentFov(me);
  const details = [];
  if (world.map === "rooftops") {
    for (const pool of world.features.pools || []) details.push({ ...centerOf(pool), kind: "pool", size: Math.max(pool.w, pool.h) });
    for (const garden of world.features.gardens || []) details.push({ ...centerOf(garden), kind: "garden", size: Math.max(garden.w, garden.h) });
    for (const vent of world.features.vents || []) details.push({ ...vent, kind: "vent", size: 54 });
    if (world.features.bridge) details.push({ ...centerOf(world.features.bridge), kind: "bridge", size: 130 });
  }
  if (world.map === "desert") {
    for (const hangar of world.features.hangars || []) details.push({ ...centerOf(hangar), kind: "hangar", size: Math.max(hangar.w, hangar.h) });
    for (const tent of world.features.tents || []) details.push({ ...centerOf(tent), kind: "tent", size: Math.max(tent.w, tent.h) });
    for (const crate of world.features.crates || []) details.push({ ...crate, kind: "crate", size: 48 });
    for (const barrier of world.features.barriers || []) details.push({ ...centerOf(barrier), kind: "barrier", size: Math.max(barrier.w, barrier.h) });
    for (const tower of world.features.towers || []) details.push({ ...tower, kind: "tower", size: 70 });
  }
  if (world.map === "warehouse") {
    for (const rail of world.features.rails || []) details.push({ ...centerOf(rail), kind: "rail", size: Math.max(rail.w, rail.h) });
    for (const storage of world.features.storage || []) details.push({ ...centerOf(storage), kind: "storage", size: Math.max(storage.w, storage.h) });
    for (const stair of world.features.stairs || []) details.push({ ...centerOf(stair), kind: "stairs", size: Math.max(stair.w, stair.h) });
    for (const column of world.features.columns || []) details.push({ ...column, kind: "column", size: 70 });
    for (const lamp of world.features.lamps || []) details.push({ ...lamp, kind: "lamp", size: 60 });
  }
  if (world.map === "forest") {
    if (world.features.treehouse) details.push({ ...centerOf(world.features.treehouse), kind: "treehouse", size: Math.max(world.features.treehouse.w, world.features.treehouse.h) });
    if (world.features.deck) details.push({ ...centerOf(world.features.deck), kind: "deck", size: Math.max(world.features.deck.w, world.features.deck.h) });
    if (world.features.stairs) details.push({ ...centerOf(world.features.stairs), kind: "woodstairs", size: Math.max(world.features.stairs.w, world.features.stairs.h) });
    if (world.features.stream) details.push({ ...centerOf(world.features.stream), kind: "stream", size: Math.max(world.features.stream.w, world.features.stream.h) });
    for (const trunk of world.features.trunks || []) details.push({ ...trunk, kind: "trunk", size: 90 });
    for (const fern of world.features.ferns || []) details.push({ ...fern, kind: "fern", size: 70 });
    for (const vine of world.features.vines || []) details.push({ ...vine, kind: "vine", size: 80 });
  }
  if (world.map === "island") {
    for (const hut of world.features.huts || []) details.push({ ...centerOf(hut), kind: "islandHut", size: Math.max(hut.w, hut.h) });
    for (const floor of world.features.floors || []) details.push({ ...floor, kind: "secondFloor", size: 70 });
    for (const palm of world.features.palms || []) details.push({ ...palm, kind: "palm", size: 110 });
    for (const rock of world.features.rocks || []) details.push({ ...rock, kind: "islandRock", size: 62 });
    for (const lagoon of world.features.lagoons || []) details.push({ ...centerOf(lagoon), kind: "lagoon", size: Math.max(lagoon.w, lagoon.h) });
  }
  if (world.map === "fort") {
    if (world.features.courtyard) details.push({ ...centerOf(world.features.courtyard), kind: "courtyard", size: Math.max(world.features.courtyard.w, world.features.courtyard.h) });
    if (world.features.void) details.push({ ...centerOf(world.features.void), kind: "void", size: Math.max(world.features.void.w, world.features.void.h) });
    if (world.features.gate) details.push({ ...centerOf(world.features.gate), kind: "gate", size: Math.max(world.features.gate.w, world.features.gate.h) });
    for (const tower of world.features.towers || []) details.push({ ...tower, kind: "fortTower", size: 92 });
    for (const stair of world.features.stairs || []) details.push({ ...centerOf(stair), kind: "fortStairs", size: Math.max(stair.w, stair.h) });
    for (const trench of world.features.trenches || []) details.push({ ...centerOf(trench), kind: "trench", size: Math.max(trench.w, trench.h) });
    for (const trap of world.traps || []) if (trap.active) details.push({ ...trap, kind: "trap", size: trap.radius * 2 });
    for (const barrack of world.features.barracks || []) details.push({ ...centerOf(barrack), kind: "barrack", size: Math.max(barrack.w, barrack.h) });
    for (const crate of world.features.crates || []) details.push({ ...crate, kind: "fortCrate", size: 48 });
    for (const flag of world.features.flags || []) details.push({ ...flag, kind: "fortFlag", size: 72 });
  }
  details
    .map((d) => ({ ...d, view: toView(me, d.x, d.y) }))
    .filter((d) => d.view.z > 25 && Math.abs(d.view.angle) < fov / 1.15 && !occluded(d.view, depths))
    .sort((a, b) => b.view.z - a.view.z)
    .forEach((d) => {
      if (world.map === "desert") drawDesertObject(d, fov);
      else if (world.map === "warehouse") drawWarehouseObject(d, fov);
      else if (world.map === "forest") drawForestObject(d, fov);
      else if (world.map === "fort") drawFortObject(d, fov);
      else if (world.map === "island") drawIslandObject(d, fov);
      else drawRooftopObject(d, fov);
    });
}

function centerOf(r) {
  return { x: r.x + r.w / 2, y: r.y + r.h / 2 };
}

function drawRooftopObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(150, (item.size * 260) / item.view.z));
  ctx.save();
  if (item.kind === "bridge") {
    ctx.strokeStyle = "#6b5643";
    ctx.lineWidth = Math.max(2, size * 0.05);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.9, sy - size * 0.26);
    ctx.lineTo(sx + size * 0.9, sy - size * 0.26);
    ctx.moveTo(sx - size * 0.9, sy + size * 0.18);
    ctx.lineTo(sx + size * 0.9, sy + size * 0.18);
    ctx.stroke();
    ctx.fillStyle = "#8b7256";
    for (let i = -5; i <= 5; i++) ctx.fillRect(sx + i * size * 0.16, sy - size * 0.18, size * 0.08, size * 0.34);
  } else if (item.kind === "pool") {
    ctx.fillStyle = "rgba(48,175,205,.8)";
    ctx.fillRect(sx - size * 0.48, sy - size * 0.22, size * 0.96, size * 0.44);
    ctx.strokeStyle = "rgba(230,235,225,.75)";
    ctx.lineWidth = Math.max(1, size * 0.05);
    ctx.strokeRect(sx - size * 0.48, sy - size * 0.22, size * 0.96, size * 0.44);
  } else if (item.kind === "garden") {
    ctx.fillStyle = "rgba(55,126,72,.82)";
    ctx.fillRect(sx - size * 0.46, sy - size * 0.28, size * 0.92, size * 0.56);
    ctx.fillStyle = "rgba(190,70,62,.8)";
    ctx.fillRect(sx - size * 0.15, sy - size * 0.18, size * 0.3, size * 0.1);
  } else {
    ctx.fillStyle = "#9ca19c";
    ctx.fillRect(sx - size * 0.28, sy - size * 0.28, size * 0.56, size * 0.56);
    ctx.fillStyle = "#4a5052";
    ctx.fillRect(sx - size * 0.18, sy - size * 0.42, size * 0.36, size * 0.18);
  }
  ctx.restore();
}

function drawDesertObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(170, (item.size * 250) / item.view.z));
  ctx.save();
  if (item.kind === "hangar") {
    ctx.fillStyle = "#c8c1ad";
    ctx.fillRect(sx - size * 0.55, sy - size * 0.38, size * 1.1, size * 0.58);
    ctx.fillStyle = "#242725";
    ctx.beginPath();
    ctx.arc(sx, sy + size * 0.18, size * 0.24, Math.PI, Math.PI * 2);
    ctx.lineTo(sx + size * 0.24, sy + size * 0.18);
    ctx.lineTo(sx - size * 0.24, sy + size * 0.18);
    ctx.fill();
    ctx.strokeStyle = "rgba(80,80,70,.35)";
    ctx.strokeRect(sx - size * 0.55, sy - size * 0.38, size * 1.1, size * 0.58);
  } else if (item.kind === "tent") {
    ctx.fillStyle = "#c09b5c";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.62, sy + size * 0.24);
    ctx.lineTo(sx, sy - size * 0.32);
    ctx.lineTo(sx + size * 0.62, sy + size * 0.24);
    ctx.closePath();
    ctx.fill();
    ctx.strokeStyle = "#6e5432";
    ctx.stroke();
    ctx.fillStyle = "#6a5136";
    ctx.fillRect(sx - size * 0.08, sy - size * 0.04, size * 0.16, size * 0.28);
  } else if (item.kind === "crate") {
    ctx.fillStyle = "#8a7354";
    ctx.fillRect(sx - size * 0.32, sy - size * 0.32, size * 0.64, size * 0.64);
    ctx.strokeStyle = "#4f412f";
    ctx.strokeRect(sx - size * 0.32, sy - size * 0.32, size * 0.64, size * 0.64);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.3, sy - size * 0.3);
    ctx.lineTo(sx + size * 0.3, sy + size * 0.3);
    ctx.moveTo(sx + size * 0.3, sy - size * 0.3);
    ctx.lineTo(sx - size * 0.3, sy + size * 0.3);
    ctx.stroke();
  } else if (item.kind === "barrier") {
    ctx.fillStyle = "#b9aa8d";
    for (let i = -3; i <= 3; i++) ctx.fillRect(sx + i * size * 0.14, sy - size * 0.2, size * 0.1, size * 0.4);
  } else {
    ctx.fillStyle = "#7a684b";
    ctx.fillRect(sx - size * 0.12, sy - size * 0.45, size * 0.24, size * 0.9);
    ctx.fillStyle = "#3f3d35";
    ctx.fillRect(sx - size * 0.32, sy - size * 0.62, size * 0.64, size * 0.22);
  }
  ctx.restore();
}

function drawWarehouseObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(170, (item.size * 245) / item.view.z));
  ctx.save();
  if (item.kind === "rail") {
    ctx.strokeStyle = "#e3ad27";
    ctx.lineWidth = Math.max(3, size * 0.035);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.65, sy - size * 0.22);
    ctx.lineTo(sx + size * 0.65, sy - size * 0.22);
    ctx.moveTo(sx - size * 0.65, sy + size * 0.02);
    ctx.lineTo(sx + size * 0.65, sy + size * 0.02);
    ctx.stroke();
    for (let i = -5; i <= 5; i++) {
      ctx.beginPath();
      ctx.moveTo(sx + i * size * 0.13, sy - size * 0.27);
      ctx.lineTo(sx + i * size * 0.13, sy + size * 0.1);
      ctx.stroke();
    }
  } else if (item.kind === "storage") {
    ctx.fillStyle = "#1f5fa8";
    ctx.fillRect(sx - size * 0.44, sy - size * 0.28, size * 0.88, size * 0.56);
    ctx.strokeStyle = "#153d6b";
    ctx.lineWidth = Math.max(1, size * 0.025);
    for (let i = -2; i <= 2; i++) {
      ctx.beginPath();
      ctx.moveTo(sx + i * size * 0.18, sy - size * 0.28);
      ctx.lineTo(sx + i * size * 0.18, sy + size * 0.28);
      ctx.stroke();
    }
    ctx.fillStyle = "#d8e1ea";
    ctx.fillRect(sx - size * 0.08, sy - size * 0.04, size * 0.16, size * 0.08);
  } else if (item.kind === "stairs") {
    ctx.strokeStyle = "#d69d24";
    ctx.lineWidth = Math.max(2, size * 0.04);
    ctx.beginPath();
    for (let i = 0; i < 7; i++) {
      const x = sx - size * 0.46 + i * size * 0.15;
      const y = sy + size * 0.2 - i * size * 0.06;
      ctx.moveTo(x, y);
      ctx.lineTo(x + size * 0.12, y);
    }
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.5, sy + size * 0.22);
    ctx.lineTo(sx + size * 0.5, sy - size * 0.18);
    ctx.stroke();
  } else if (item.kind === "column") {
    ctx.fillStyle = "#c6c9c3";
    ctx.fillRect(sx - size * 0.1, sy - size * 0.65, size * 0.2, size * 1.3);
    ctx.fillStyle = "#71756f";
    ctx.fillRect(sx - size * 0.18, sy + size * 0.58, size * 0.36, size * 0.12);
  } else {
    ctx.fillStyle = "rgba(255,205,90,.82)";
    ctx.beginPath();
    ctx.arc(sx, sy - size * 0.2, size * 0.18, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "#3e3a31";
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.55);
    ctx.lineTo(sx, sy - size * 0.28);
    ctx.stroke();
  }
  ctx.restore();
}

function drawForestObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(190, (item.size * 250) / item.view.z));
  ctx.save();
  if (item.kind === "treehouse") {
    ctx.fillStyle = "#5a3823";
    ctx.fillRect(sx - size * 0.42, sy - size * 0.5, size * 0.84, size * 0.48);
    ctx.fillStyle = "#2b1d14";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.5, sy - size * 0.5);
    ctx.lineTo(sx, sy - size * 0.78);
    ctx.lineTo(sx + size * 0.5, sy - size * 0.5);
    ctx.closePath();
    ctx.fill();
    ctx.strokeStyle = "#9a6033";
    ctx.lineWidth = Math.max(2, size * 0.03);
    ctx.strokeRect(sx - size * 0.5, sy - size * 0.03, size, size * 0.16);
    ctx.fillStyle = "#90b7a4";
    ctx.fillRect(sx - size * 0.28, sy - size * 0.39, size * 0.18, size * 0.18);
    ctx.fillRect(sx + size * 0.12, sy - size * 0.39, size * 0.18, size * 0.18);
  } else if (item.kind === "deck") {
    ctx.strokeStyle = "#a46a38";
    ctx.lineWidth = Math.max(2, size * 0.035);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.7, sy - size * 0.12);
    ctx.lineTo(sx + size * 0.7, sy - size * 0.12);
    ctx.moveTo(sx - size * 0.7, sy + size * 0.08);
    ctx.lineTo(sx + size * 0.7, sy + size * 0.08);
    ctx.stroke();
    for (let i = -6; i <= 6; i++) {
      ctx.beginPath();
      ctx.moveTo(sx + i * size * 0.11, sy - size * 0.16);
      ctx.lineTo(sx + i * size * 0.11, sy + size * 0.14);
      ctx.stroke();
    }
  } else if (item.kind === "woodstairs") {
    ctx.strokeStyle = "#b7793d";
    ctx.lineWidth = Math.max(2, size * 0.035);
    ctx.beginPath();
    for (let i = 0; i < 9; i++) {
      const x = sx - size * 0.28 + Math.sin(i * 0.8) * size * 0.16;
      const y = sy - size * 0.42 + i * size * 0.1;
      ctx.moveTo(x - size * 0.16, y);
      ctx.lineTo(x + size * 0.16, y);
    }
    ctx.stroke();
  } else if (item.kind === "stream") {
    ctx.fillStyle = "rgba(99,160,152,.65)";
    ctx.fillRect(sx - size * 0.7, sy - size * 0.09, size * 1.4, size * 0.18);
    ctx.strokeStyle = "rgba(220,245,235,.55)";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.65, sy);
    ctx.bezierCurveTo(sx - size * 0.2, sy - size * 0.08, sx + size * 0.2, sy + size * 0.08, sx + size * 0.65, sy);
    ctx.stroke();
  } else if (item.kind === "trunk") {
    ctx.fillStyle = "#4b301f";
    ctx.fillRect(sx - size * 0.12, sy - size * 0.8, size * 0.24, size * 1.55);
    ctx.strokeStyle = "#2a1b12";
    ctx.lineWidth = Math.max(2, size * 0.03);
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.45);
    ctx.lineTo(sx - size * 0.52, sy - size * 0.92);
    ctx.moveTo(sx, sy - size * 0.35);
    ctx.lineTo(sx + size * 0.56, sy - size * 0.78);
    ctx.stroke();
  } else if (item.kind === "vine") {
    ctx.strokeStyle = "#2e6d34";
    ctx.lineWidth = Math.max(2, size * 0.04);
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.7);
    ctx.bezierCurveTo(sx - size * 0.28, sy - size * 0.2, sx + size * 0.25, sy + size * 0.15, sx, sy + size * 0.6);
    ctx.stroke();
  } else {
    ctx.fillStyle = "#1d6a34";
    for (let i = 0; i < 9; i++) {
      ctx.beginPath();
      ctx.ellipse(sx + Math.cos(i) * size * 0.14, sy + Math.sin(i * 1.7) * size * 0.12, size * 0.16, size * 0.05, i, 0, Math.PI * 2);
      ctx.fill();
    }
  }
  ctx.restore();
}

function drawFortObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(180, (item.size * 250) / item.view.z));
  ctx.save();
  if (item.kind === "fortTower") {
    ctx.fillStyle = "#8d8574";
    ctx.fillRect(sx - size * 0.28, sy - size * 0.72, size * 0.56, size * 1.1);
    ctx.fillStyle = "#5f584c";
    for (let i = -2; i <= 2; i++) ctx.fillRect(sx + i * size * 0.12 - size * 0.035, sy - size * 0.86, size * 0.07, size * 0.18);
    ctx.strokeStyle = "rgba(50,47,40,.38)";
    ctx.lineWidth = Math.max(1, size * 0.012);
    for (let y = sy - size * 0.62; y < sy + size * 0.32; y += size * 0.14) {
      ctx.beginPath();
      ctx.moveTo(sx - size * 0.26, y);
      ctx.lineTo(sx + size * 0.26, y);
      ctx.stroke();
    }
    for (let x = sx - size * 0.2; x < sx + size * 0.25; x += size * 0.14) {
      ctx.beginPath();
      ctx.moveTo(x, sy - size * 0.58);
      ctx.lineTo(x, sy + size * 0.34);
      ctx.stroke();
    }
    ctx.fillStyle = "#20201d";
    ctx.fillRect(sx - size * 0.1, sy - size * 0.18, size * 0.2, size * 0.28);
    ctx.strokeStyle = "rgba(45,42,36,.55)";
    ctx.strokeRect(sx - size * 0.28, sy - size * 0.72, size * 0.56, size * 1.1);
  } else if (item.kind === "barrack") {
    ctx.fillStyle = "#756a56";
    ctx.fillRect(sx - size * 0.5, sy - size * 0.34, size, size * 0.58);
    ctx.fillStyle = "#3c352c";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.58, sy - size * 0.34);
    ctx.lineTo(sx, sy - size * 0.62);
    ctx.lineTo(sx + size * 0.58, sy - size * 0.34);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = "#181815";
    ctx.fillRect(sx - size * 0.1, sy - size * 0.08, size * 0.2, size * 0.32);
  } else if (item.kind === "gate") {
    ctx.fillStyle = "#8d8574";
    ctx.fillRect(sx - size * 0.55, sy - size * 0.58, size * 1.1, size * 0.28);
    ctx.fillStyle = "#6f6b5f";
    for (let i = -4; i <= 4; i++) ctx.fillRect(sx + i * size * 0.12 - size * 0.04, sy - size * 0.72, size * 0.08, size * 0.16);
    ctx.fillStyle = world.gateClosedLeft > 0 ? "#3a2a1d" : "rgba(76,55,39,.42)";
    ctx.fillRect(sx - size * 0.38, sy - size * 0.36, size * 0.76, size * 0.72);
    ctx.strokeStyle = "#1f1711";
    ctx.lineWidth = Math.max(2, size * 0.035);
    for (let i = -3; i <= 3; i++) {
      ctx.beginPath();
      ctx.moveTo(sx + i * size * 0.13, sy - size * 0.48);
      ctx.lineTo(sx + i * size * 0.13, sy + size * 0.34);
      ctx.stroke();
    }
  } else if (item.kind === "courtyard") {
    ctx.fillStyle = "rgba(126,132,96,.42)";
    ctx.fillRect(sx - size * 0.62, sy - size * 0.14, size * 1.24, size * 0.28);
    ctx.strokeStyle = "rgba(215,207,172,.45)";
    ctx.strokeRect(sx - size * 0.62, sy - size * 0.14, size * 1.24, size * 0.28);
  } else if (item.kind === "void") {
    const glow = ctx.createRadialGradient(sx, sy, 4, sx, sy, size * 0.7);
    glow.addColorStop(0, "rgba(80,25,120,.82)");
    glow.addColorStop(0.55, "rgba(22,8,42,.76)");
    glow.addColorStop(1, "rgba(22,8,42,0)");
    ctx.fillStyle = glow;
    ctx.beginPath();
    ctx.ellipse(sx, sy, size * 0.62, size * 0.22, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "rgba(190,140,255,.45)";
    ctx.stroke();
  } else if (item.kind === "fortStairs") {
    ctx.fillStyle = "#8d8574";
    ctx.strokeStyle = "rgba(48,43,35,.62)";
    for (let i = 0; i < 6; i++) {
      const stepW = size * (0.68 - i * 0.055);
      const stepH = size * 0.08;
      const yy = sy + size * 0.22 - i * size * 0.085;
      ctx.fillRect(sx - stepW / 2, yy, stepW, stepH);
      ctx.strokeRect(sx - stepW / 2, yy, stepW, stepH);
    }
    ctx.fillStyle = "rgba(210,200,172,.28)";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.34, sy + size * 0.2);
    ctx.lineTo(sx + size * 0.34, sy + size * 0.2);
    ctx.lineTo(sx + size * 0.18, sy - size * 0.3);
    ctx.lineTo(sx - size * 0.18, sy - size * 0.3);
    ctx.closePath();
    ctx.fill();
  } else if (item.kind === "trench") {
    ctx.fillStyle = "rgba(38,27,20,.88)";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.12, size * 0.62, size * 0.18, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "rgba(116,72,55,.72)";
    ctx.lineWidth = Math.max(2, size * 0.04);
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.1, size * 0.66, size * 0.2, 0, 0, Math.PI * 2);
    ctx.stroke();
  } else if (item.kind === "trap") {
    ctx.fillStyle = "rgba(0,0,0,.35)";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.24, size * 0.38, size * 0.1, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "#3b3326";
    ctx.strokeStyle = "#f0c35d";
    ctx.lineWidth = Math.max(2, size * 0.045);
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.22);
    ctx.lineTo(sx + size * 0.34, sy + size * 0.2);
    ctx.lineTo(sx - size * 0.34, sy + size * 0.2);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#f0c35d";
    ctx.font = `${Math.max(10, size * 0.16)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("!", sx, sy + size * 0.08);
  } else if (item.kind === "fortFlag") {
    ctx.strokeStyle = "#2f2b23";
    ctx.lineWidth = Math.max(2, size * 0.035);
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.75);
    ctx.lineTo(sx, sy + size * 0.32);
    ctx.stroke();
    ctx.fillStyle = "#b3312b";
    ctx.beginPath();
    ctx.moveTo(sx, sy - size * 0.72);
    ctx.lineTo(sx + size * 0.48, sy - size * 0.58);
    ctx.lineTo(sx, sy - size * 0.44);
    ctx.closePath();
    ctx.fill();
  } else {
    ctx.fillStyle = "#6b5a41";
    ctx.fillRect(sx - size * 0.34, sy - size * 0.3, size * 0.68, size * 0.6);
    ctx.strokeStyle = "#3f3426";
    ctx.strokeRect(sx - size * 0.34, sy - size * 0.3, size * 0.68, size * 0.6);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.32, sy - size * 0.28);
    ctx.lineTo(sx + size * 0.32, sy + size * 0.28);
    ctx.moveTo(sx + size * 0.32, sy - size * 0.28);
    ctx.lineTo(sx - size * 0.32, sy + size * 0.28);
    ctx.stroke();
  }
  ctx.restore();
}

function drawIslandObject(item, fov) {
  const sx = canvas.clientWidth / 2 + (item.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
  const sy = projectY(15000 / item.view.z);
  const size = Math.max(12, Math.min(175, (item.size * 240) / item.view.z));
  ctx.save();
  if (item.kind === "palm") {
    ctx.strokeStyle = "#5f3d25";
    ctx.lineWidth = Math.max(4, size * 0.08);
    ctx.beginPath();
    ctx.moveTo(sx, sy + size * 0.42);
    ctx.quadraticCurveTo(sx - size * 0.08, sy - size * 0.1, sx + size * 0.04, sy - size * 0.52);
    ctx.stroke();
    ctx.fillStyle = "#2f7e42";
    for (let i = 0; i < 6; i++) {
      const a = -Math.PI * 0.9 + i * 0.36;
      ctx.beginPath();
      ctx.ellipse(sx + Math.cos(a) * size * 0.28, sy - size * 0.52 + Math.sin(a) * size * 0.2, size * 0.32, size * 0.07, a, 0, Math.PI * 2);
      ctx.fill();
    }
  } else if (item.kind === "islandHut") {
    ctx.fillStyle = "#8b6842";
    ctx.fillRect(sx - size * 0.48, sy - size * 0.18, size * 0.96, size * 0.44);
    ctx.fillStyle = "#5c3b22";
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.58, sy - size * 0.18);
    ctx.lineTo(sx, sy - size * 0.52);
    ctx.lineTo(sx + size * 0.58, sy - size * 0.18);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = "#21170f";
    ctx.fillRect(sx - size * 0.1, sy + size * 0.02, size * 0.2, size * 0.24);
  } else if (item.kind === "lagoon") {
    ctx.fillStyle = "rgba(52,174,194,.7)";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.05, size * 0.6, size * 0.22, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "rgba(230,255,245,.5)";
    ctx.stroke();
  } else if (item.kind === "secondFloor") {
    ctx.fillStyle = "#8f7f5d";
    ctx.strokeStyle = "rgba(42,30,18,.7)";
    ctx.lineWidth = Math.max(2, size * 0.035);
    for (let i = 0; i < 5; i++) {
      const stepW = size * (0.55 + i * 0.07);
      const yy = sy + size * 0.28 - i * size * 0.09;
      ctx.fillRect(sx - stepW / 2, yy, stepW, size * 0.06);
      ctx.strokeRect(sx - stepW / 2, yy, stepW, size * 0.06);
    }
    ctx.fillStyle = "#f0c35d";
    ctx.font = `${Math.max(10, size * 0.14)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("2F", sx, sy - size * 0.2);
  } else {
    ctx.fillStyle = "#6f6757";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.08, size * 0.34, size * 0.22, -0.15, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "rgba(255,255,255,.14)";
    ctx.beginPath();
    ctx.ellipse(sx - size * 0.09, sy, size * 0.12, size * 0.05, -0.3, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawPlayers(me, depths) {
  const fov = currentFov(me);
  const others = world.players
    .filter((p) => p.id !== myId && p.hp > 0)
    .map((p) => ({ ...p, view: toView(me, p.x, p.y) }))
    .filter((p) => p.view.z > 20 && Math.abs(p.view.angle) < fov / 1.5)
    .sort((a, b) => b.view.z - a.view.z);
  for (const p of others) {
    if (occluded(p.view, depths)) continue;
    const size = Math.min(canvas.clientHeight * 0.75, 34000 / p.view.z);
    const sx = canvas.clientWidth / 2 + (p.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const groundSy = projectY(size * 0.16);
    const airShift = p.parachuting ? Math.min(canvas.clientHeight * 0.58, (p.altitude || 0) * 0.22 + size * 0.28) : 0;
    const sy = groundSy - airShift;
    ctx.fillStyle = "rgba(0,0,0,.38)";
    ctx.beginPath();
    ctx.ellipse(sx, groundSy + size * 0.48, size * 0.32, size * 0.08, 0, 0, Math.PI * 2);
    ctx.fill();
    if (p.parachuting) {
      ctx.fillStyle = "rgba(245,245,235,.88)";
      ctx.beginPath();
      ctx.arc(sx, sy - size * 0.98, size * 0.34, Math.PI, Math.PI * 2);
      ctx.lineTo(sx + size * 0.34, sy - size * 0.98);
      ctx.closePath();
      ctx.fill();
      ctx.strokeStyle = "rgba(60,60,55,.55)";
      ctx.lineWidth = Math.max(1, size * 0.012);
      ctx.beginPath();
      ctx.moveTo(sx - size * 0.24, sy - size * 0.98);
      ctx.lineTo(sx - size * 0.1, sy - size * 0.58);
      ctx.moveTo(sx + size * 0.24, sy - size * 0.98);
      ctx.lineTo(sx + size * 0.1, sy - size * 0.58);
      ctx.stroke();
    }
    const bodyGrad = ctx.createLinearGradient(sx - size * 0.22, sy - size * 0.36, sx + size * 0.22, sy + size * 0.36);
    bodyGrad.addColorStop(0, "rgba(255,255,255,.18)");
    bodyGrad.addColorStop(0.45, p.color);
    bodyGrad.addColorStop(1, "rgba(0,0,0,.42)");
    ctx.fillStyle = bodyGrad;
    ctx.fillRect(sx - size * 0.22, sy - size * 0.36, size * 0.44, size * 0.72);
    ctx.fillStyle = "rgba(255,255,255,.18)";
    ctx.fillRect(sx - size * 0.18, sy - size * 0.32, size * 0.08, size * 0.62);
    ctx.fillStyle = p.color;
    ctx.beginPath();
    ctx.arc(sx, sy - size * 0.5, size * 0.19, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "rgba(0,0,0,.18)";
    ctx.beginPath();
    ctx.arc(sx + size * 0.06, sy - size * 0.47, size * 0.16, 0, Math.PI * 2);
    ctx.fill();
    drawForwardWeaponIcon(sx + size * 0.09, sy - size * 0.15, size / 260, weapon(p.weapon));
    ctx.fillStyle = "#f1f3ee";
    ctx.font = `${Math.max(12, size * 0.08)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText(p.name, sx, sy - size * 0.75);
  }
}

function drawHumanPlayerIndicator(me) {
  const other = world.players.find((p) => p.id !== myId && !p.bot && p.hp > 0 && !p.eliminated);
  if (!other) return;
  const view = toView(me, other.x, other.y);
  const fov = currentFov(me);
  if (view.z > 20 && Math.abs(view.angle) < fov / 2) return;
  const direction = view.angle < 0 ? "LEFT" : "RIGHT";
  const distance = Math.round(Math.hypot(other.x - me.x, other.y - me.y) / 10);
  const label = world.mode === "fort-defense" ? "TEAMMATE" : "ENEMY";
  ctx.save();
  ctx.fillStyle = "rgba(10, 12, 11, 0.72)";
  roundRect(canvas.clientWidth / 2 - 82, 16, 164, 32, 6);
  ctx.fill();
  ctx.fillStyle = world.mode === "fort-defense" ? "#7ed8ff" : "#ffcb4d";
  ctx.font = "700 12px system-ui";
  ctx.textAlign = "center";
  ctx.fillText(`${direction}  ${label}  ${distance}m`, canvas.clientWidth / 2, 37);
  ctx.restore();
}

function drawMonsters(me, depths) {
  const fov = currentFov(me);
  const monsters = (world.monsters || [])
    .filter((m) => m.hp > 0)
    .map((m) => ({ ...m, view: toView(me, m.x, m.y) }))
    .filter((m) => m.view.z > 20 && Math.abs(m.view.angle) < fov / 1.4)
    .sort((a, b) => b.view.z - a.view.z);
  for (const monster of monsters) {
    if (occluded(monster.view, depths)) continue;
    const size = Math.min(canvas.clientHeight * 0.82, 42000 / monster.view.z);
    const sx = canvas.clientWidth / 2 + (monster.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(size * 0.18);
    ctx.save();
    ctx.fillStyle = "rgba(0,0,0,.42)";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.5, size * 0.34, size * 0.1, 0, 0, Math.PI * 2);
    ctx.fill();
    const monsterGrad = ctx.createRadialGradient(sx - size * 0.08, sy - size * 0.22, size * 0.06, sx, sy, size * 0.48);
    monsterGrad.addColorStop(0, "rgba(255,210,170,.22)");
    monsterGrad.addColorStop(0.38, monster.color || "#8f3630");
    monsterGrad.addColorStop(1, "rgba(38,18,16,.9)");
    ctx.fillStyle = monsterGrad;
    ctx.beginPath();
    ctx.ellipse(sx, sy - size * 0.06, size * 0.28, size * 0.45, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "#211714";
    ctx.beginPath();
    ctx.arc(sx - size * 0.1, sy - size * 0.18, size * 0.035, 0, Math.PI * 2);
    ctx.arc(sx + size * 0.1, sy - size * 0.18, size * 0.035, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "#241612";
    ctx.lineWidth = Math.max(2, size * 0.025);
    ctx.beginPath();
    ctx.moveTo(sx - size * 0.3, sy - size * 0.12);
    ctx.lineTo(sx - size * 0.52, sy + size * 0.12);
    ctx.moveTo(sx + size * 0.3, sy - size * 0.12);
    ctx.lineTo(sx + size * 0.52, sy + size * 0.12);
    ctx.moveTo(sx - size * 0.18, sy + size * 0.28);
    ctx.lineTo(sx - size * 0.32, sy + size * 0.48);
    ctx.moveTo(sx + size * 0.18, sy + size * 0.28);
    ctx.lineTo(sx + size * 0.32, sy + size * 0.48);
    ctx.stroke();
    const barW = size * 0.52;
    ctx.fillStyle = "rgba(0,0,0,.65)";
    ctx.fillRect(sx - barW / 2, sy - size * 0.66, barW, Math.max(4, size * 0.045));
    ctx.fillStyle = "#d8483c";
    ctx.fillRect(sx - barW / 2, sy - size * 0.66, barW * (monster.hp / monster.maxHp), Math.max(4, size * 0.045));
    ctx.fillStyle = "#f1f3ee";
    ctx.font = `${Math.max(11, size * 0.07)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText(monster.name, sx, sy - size * 0.76);
    ctx.restore();
  }
}

function drawTanks(me, depths) {
  const fov = currentFov(me);
  const tanks = (world.tanks || [])
    .filter((t) => t.hp > 0)
    .map((t) => ({ ...t, view: toView(me, t.x, t.y) }))
    .filter((t) => t.view.z > 25 && Math.abs(t.view.angle) < fov / 1.25)
    .sort((a, b) => b.view.z - a.view.z);
  for (const tank of tanks) {
    if (occluded(tank.view, depths)) continue;
    const size = Math.min(canvas.clientHeight * 0.55, 56000 / tank.view.z);
    const sx = canvas.clientWidth / 2 + (tank.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(size * 0.26);
    drawTankSprite(sx, sy, size, tank);
  }
}

function drawTankSprite(x, y, size, tank) {
  ctx.save();
  ctx.translate(x, y);
  const s = size / 220;
  ctx.fillStyle = "rgba(0,0,0,.42)";
  ctx.beginPath();
  ctx.ellipse(0, 54 * s, 88 * s, 16 * s, 0, 0, Math.PI * 2);
  ctx.fill();
  if (tank.vehicle) {
    ctx.fillStyle = tank.color || "#35735f";
    ctx.strokeStyle = "#151916";
    ctx.lineWidth = 3 * s;
    ctx.beginPath();
    ctx.roundRect(-82 * s, -28 * s, 164 * s, 62 * s, 14 * s);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "rgba(160,210,220,.55)";
    ctx.fillRect(-42 * s, -50 * s, 84 * s, 28 * s);
    ctx.strokeRect(-42 * s, -50 * s, 84 * s, 28 * s);
    ctx.fillStyle = "#171b19";
    for (const wx of [-62, -22, 22, 62]) {
      ctx.beginPath();
      ctx.arc(wx * s, 36 * s, 15 * s, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = "#56615b";
      ctx.beginPath();
      ctx.arc(wx * s, 36 * s, 6 * s, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = "#171b19";
    }
    if (tank.driver) {
      ctx.fillStyle = "#f3f0df";
      ctx.font = `${Math.max(11, size * 0.055)}px system-ui`;
      ctx.textAlign = "center";
      ctx.fillText("DRIVEN", 0, -74 * s);
    }
    ctx.restore();
    return;
  }
  ctx.fillStyle = tank.color || "#697b2f";
  ctx.strokeStyle = "#1c2115";
  ctx.lineWidth = 3 * s;
  ctx.beginPath();
  ctx.roundRect(-86 * s, -20 * s, 172 * s, 48 * s, 8 * s);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "#303820";
  ctx.beginPath();
  ctx.roundRect(-78 * s, 24 * s, 156 * s, 32 * s, 16 * s);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "#7f923d";
  ctx.beginPath();
  ctx.roundRect(-26 * s, -56 * s, 62 * s, 38 * s, 8 * s);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "#56682b";
  ctx.fillRect(26 * s, -42 * s, 92 * s, 10 * s);
  ctx.strokeRect(26 * s, -42 * s, 92 * s, 10 * s);
  ctx.fillStyle = "#738139";
  for (let i = -3; i <= 3; i++) {
    ctx.beginPath();
    ctx.arc(i * 23 * s, 40 * s, 12 * s, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
  }
  ctx.strokeStyle = "#10130c";
  ctx.lineWidth = 2 * s;
  ctx.beginPath();
  ctx.moveTo(-92 * s, 58 * s);
  ctx.lineTo(92 * s, 58 * s);
  ctx.stroke();
  if (tank.driver) {
    ctx.fillStyle = "#f3f0df";
    ctx.font = `${Math.max(11, size * 0.055)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("DRIVEN", 0, -72 * s);
  }
  ctx.fillStyle = "#d8483c";
  ctx.fillRect(-70 * s, 66 * s, 140 * s * (tank.hp / 260), 8 * s);
  ctx.strokeStyle = "rgba(0,0,0,.75)";
  ctx.strokeRect(-70 * s, 66 * s, 140 * s, 8 * s);
  ctx.restore();
}

function drawMachineGuns(me, depths) {
  const fov = currentFov(me);
  const guns = (world.machineGuns || [])
    .filter((g) => g.hp > 0)
    .map((g) => ({ ...g, view: toView(me, g.x, g.y) }))
    .filter((g) => g.view.z > 20 && Math.abs(g.view.angle) < fov / 1.2)
    .sort((a, b) => b.view.z - a.view.z);
  for (const gun of guns) {
    if (occluded(gun.view, depths)) continue;
    const size = Math.min(canvas.clientHeight * 0.38, 36000 / gun.view.z);
    const sx = canvas.clientWidth / 2 + (gun.view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(size * 0.18);
    drawMachineGunSprite(sx, sy, size, gun);
  }
}

function drawMachineGunSprite(x, y, size, gun) {
  ctx.save();
  ctx.translate(x, y);
  const s = size / 190;
  ctx.fillStyle = "rgba(0,0,0,.42)";
  ctx.beginPath();
  ctx.ellipse(0, 58 * s, 82 * s, 14 * s, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.strokeStyle = "#111";
  ctx.lineWidth = 5 * s;
  ctx.beginPath();
  ctx.moveTo(-28 * s, 16 * s);
  ctx.lineTo(-92 * s, 72 * s);
  ctx.moveTo(28 * s, 16 * s);
  ctx.lineTo(92 * s, 72 * s);
  ctx.moveTo(0, 14 * s);
  ctx.lineTo(0, 84 * s);
  ctx.stroke();
  ctx.fillStyle = "#22282a";
  ctx.strokeStyle = "#0d0f10";
  ctx.lineWidth = 3 * s;
  ctx.beginPath();
  ctx.roundRect(-54 * s, -24 * s, 110 * s, 34 * s, 6 * s);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "#101315";
  ctx.fillRect(-130 * s, -15 * s, 82 * s, 10 * s);
  ctx.fillRect(52 * s, -13 * s, 82 * s, 8 * s);
  ctx.fillStyle = "#4b5150";
  for (let i = 0; i < 6; i++) ctx.fillRect((-34 + i * 12) * s, 12 * s, 5 * s, 32 * s);
  ctx.fillStyle = "#caa45c";
  for (let i = 0; i < 7; i++) {
    ctx.beginPath();
    ctx.arc((-30 + i * 10) * s, (20 + i * 4) * s, 3.4 * s, 0, Math.PI * 2);
    ctx.fill();
  }
  if (gun.gunner) {
    ctx.fillStyle = "#f3f0df";
    ctx.font = `${Math.max(11, size * 0.06)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("MANNED", 0, -42 * s);
  }
  ctx.fillStyle = "#d8483c";
  ctx.fillRect(-50 * s, 78 * s, 100 * s * (gun.hp / 180), 7 * s);
  ctx.restore();
}

function drawPickups(me, depths) {
  const fov = currentFov(me);
  for (const item of world.pickups) {
    const view = toView(me, item.x, item.y);
    if (view.z < 20 || Math.abs(view.angle) > fov / 1.35 || occluded(view, depths)) continue;
    const size = Math.min(92, 14500 / view.z);
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(14000 / view.z);
    ctx.fillStyle = "rgba(0,0,0,.45)";
    ctx.beginPath();
    ctx.ellipse(sx, sy + size * 0.4, size * 0.55, size * 0.14, 0, 0, Math.PI * 2);
    ctx.fill();
    if (item.gear) drawGearIcon(sx, sy - size * 0.12, size, item.gear);
    else drawForwardWeaponIcon(sx, sy - size * 0.18, size / 150, weapon(item.weapon));
  }
}

function drawGearIcon(x, y, size, gear) {
  ctx.save();
  ctx.translate(x, y);
  ctx.fillStyle = gear === "helmet" ? "#c8b58d" : gear === "shield" ? "#252b31" : "#9d8056";
  ctx.strokeStyle = "#141414";
  ctx.lineWidth = Math.max(2, size * 0.04);
  if (gear === "helmet") {
    ctx.beginPath();
    ctx.arc(0, 0, size * 0.28, Math.PI, Math.PI * 2);
    ctx.lineTo(size * 0.28, size * 0.2);
    ctx.lineTo(-size * 0.28, size * 0.2);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();
  } else if (gear === "shield") {
    ctx.beginPath();
    ctx.roundRect(-size * 0.22, -size * 0.34, size * 0.44, size * 0.68, size * 0.08);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#89a0a6";
    ctx.fillRect(-size * 0.12, -size * 0.22, size * 0.24, size * 0.1);
  } else {
    ctx.beginPath();
    ctx.roundRect(-size * 0.32, -size * 0.26, size * 0.64, size * 0.58, size * 0.09);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "rgba(70,50,32,.55)";
    for (let i = -1; i <= 1; i++) ctx.fillRect(i * size * 0.14 - size * 0.04, size * 0.02, size * 0.08, size * 0.22);
  }
  ctx.fillStyle = "#f3f0df";
  ctx.font = `${Math.max(10, size * 0.12)}px system-ui`;
  ctx.textAlign = "center";
  ctx.fillText(gear === "helmet" ? "+20" : gear === "shield" ? "+10" : "+20", 0, size * 0.52);
  ctx.restore();
}

function drawSupplyDrops(me, depths) {
  const fov = currentFov(me);
  for (const box of world.supplyDrops || []) {
    const view = toView(me, box.x, box.y);
    if (view.z < 25 || Math.abs(view.angle) > fov / 1.2 || occluded(view, depths)) continue;
    const size = Math.min(120, 22000 / view.z);
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(12000 / view.z);
    ctx.save();
    ctx.translate(sx, sy);
    ctx.fillStyle = "rgba(0,0,0,.45)";
    ctx.beginPath();
    ctx.ellipse(0, size * 0.42, size * 0.58, size * 0.14, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "#b32626";
    ctx.strokeStyle = "#3b1111";
    ctx.lineWidth = Math.max(2, size * 0.04);
    ctx.beginPath();
    ctx.roundRect(-size * 0.36, -size * 0.28, size * 0.72, size * 0.58, size * 0.08);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#f3f0df";
    ctx.font = `${Math.max(11, size * 0.12)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("SUPPLY", 0, size * 0.05);
    ctx.restore();
  }
}

function drawPlacedC4(me, depths) {
  const fov = currentFov(me);
  for (const c4 of world.placedC4 || []) {
    const view = toView(me, c4.x, c4.y);
    if (view.z < 20 || Math.abs(view.angle) > fov / 1.2 || occluded(view, depths)) continue;
    const size = Math.min(70, 9500 / view.z);
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(9000 / view.z);
    ctx.save();
    ctx.translate(sx, sy);
    ctx.fillStyle = "rgba(0,0,0,.42)";
    ctx.beginPath();
    ctx.ellipse(0, size * 0.5, size * 0.55, size * 0.15, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "#5f4d40";
    ctx.strokeStyle = "#221a14";
    ctx.lineWidth = Math.max(2, size * 0.05);
    ctx.beginPath();
    ctx.roundRect(-size * 0.42, -size * 0.2, size * 0.84, size * 0.52, size * 0.08);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#6fbf45";
    ctx.fillRect(-size * 0.24, -size * 0.08, size * 0.48, size * 0.12);
    ctx.fillStyle = "#161616";
    ctx.font = `${Math.max(9, size * 0.18)}px system-ui`;
    ctx.textAlign = "center";
    ctx.fillText("C4", 0, size * 0.2);
    ctx.restore();
  }
}

function drawTripwires(me, depths) {
  const fov = currentFov(me);
  for (const wire of world.tripwires || []) {
    if (!wire.active) continue;
    const a = toView(me, wire.ax, wire.ay);
    const b = toView(me, wire.bx, wire.by);
    if (a.z < 20 && b.z < 20) continue;
    if (Math.abs(a.angle) > fov && Math.abs(b.angle) > fov) continue;
    const ax = canvas.clientWidth / 2 + (a.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const bx = canvas.clientWidth / 2 + (b.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const ay = projectY(6000 / Math.max(80, a.z));
    const by = projectY(6000 / Math.max(80, b.z));
    ctx.save();
    ctx.globalCompositeOperation = "lighter";
    ctx.strokeStyle = "rgba(255,45,69,.32)";
    ctx.lineWidth = 10;
    ctx.beginPath();
    ctx.moveTo(ax, ay);
    ctx.lineTo(bx, by);
    ctx.stroke();
    ctx.strokeStyle = "rgba(255,238,238,.95)";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(ax, ay);
    ctx.lineTo(bx, by);
    ctx.stroke();
    ctx.restore();
  }
}

function drawBulletHoles(me, depths) {
  const fov = currentFov(me);
  for (const hole of world.bulletHoles || []) {
    const view = toView(me, hole.x, hole.y);
    if (view.z < 18 || Math.abs(view.angle) > fov / 1.15 || occluded(view, depths)) continue;
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(((hole.seed - 0.5) * 22000) / view.z);
    const size = Math.max(3, Math.min(24, (hole.size * 420) / view.z));
    const glow = Math.max(0.08, 0.34 - view.z / 1800);
    ctx.fillStyle = `rgba(0, 0, 0, ${0.85 - view.z / 2500})`;
    ctx.beginPath();
    ctx.ellipse(sx, sy, size * 1.25, size, hole.seed * Math.PI, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = `rgba(210, 210, 190, ${glow})`;
    ctx.lineWidth = Math.max(1, size * 0.16);
    ctx.beginPath();
    ctx.arc(sx, sy, size * 1.45, 0, Math.PI * 2);
    ctx.stroke();
  }
}

function drawExplosions(me, depths) {
  const fov = currentFov(me);
  for (const blast of world.explosions || []) {
    const view = toView(me, blast.x, blast.y);
    if (view.z < 20 || Math.abs(view.angle) > fov / 1.05 || occluded(view, depths)) continue;
    const age = Date.now() - blast.created;
    const t = Math.min(1, age / 650);
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY(9000 / view.z);
    const size = Math.min(canvas.clientHeight * 0.7, (blast.radius * (1.15 + t * 1.7) * 260) / view.z);
    ctx.save();
    ctx.globalAlpha = 1 - t;
    const gradient = ctx.createRadialGradient(sx, sy, size * 0.08, sx, sy, size);
    gradient.addColorStop(0, "rgba(255,245,160,1)");
    gradient.addColorStop(0.28, "rgba(255,130,48,.9)");
    gradient.addColorStop(0.65, "rgba(120,80,45,.45)");
    gradient.addColorStop(1, "rgba(40,35,30,0)");
    ctx.fillStyle = gradient;
    ctx.beginPath();
    ctx.arc(sx, sy, size, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = `rgba(255,230,150,${0.8 - t * 0.6})`;
    ctx.lineWidth = Math.max(2, size * 0.05);
    ctx.beginPath();
    ctx.arc(sx, sy, size * (0.55 + t * 0.32), 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();
  }
}

function drawSmoke(me, depths) {
  const fov = currentFov(me);
  for (const puff of world.smoke) {
    const view = toView(me, puff.x, puff.y);
    if (view.z < 20 || Math.abs(view.angle) > fov / 1.1 || occluded(view, depths)) continue;
    const sx = canvas.clientWidth / 2 + (view.angle / (fov / 2)) * (canvas.clientWidth / 2);
    const sy = projectY();
    const radius = Math.min(canvas.clientHeight * 0.7, 42000 / view.z);
    ctx.globalAlpha = 0.45;
    for (let i = 0; i < 10; i++) {
      ctx.fillStyle = i % 2 ? "#d0d6cc" : "#aeb8ae";
      ctx.beginPath();
      ctx.arc(sx + Math.cos(i * 1.7) * radius * 0.18, sy + Math.sin(i) * radius * 0.12, radius * (0.22 + i * 0.025), 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;
  }
}

function toView(me, x, y) {
  const dx = x - me.x;
  const dy = y - me.y;
  const dist = Math.hypot(dx, dy);
  let angle = Math.atan2(dy, dx) - me.angle;
  while (angle > Math.PI) angle -= Math.PI * 2;
  while (angle < -Math.PI) angle += Math.PI * 2;
  return { angle, z: dist * Math.cos(angle), dist };
}

function occluded(view, depths) {
  const me = world.players.find((p) => p.id === myId);
  const fov = me ? currentFov(me) : baseFov;
  const index = Math.floor(((view.angle + fov / 2) / fov) * (rays - 1));
  return depths[Math.max(0, Math.min(rays - 1, index))] < view.z - 24;
}

function drawCrosshair(offset = { x: 0, y: 0 }) {
  const x = canvas.clientWidth / 2 + offset.x;
  const y = aimCenterY() + offset.y;
  if (world.map === "fort") {
    ctx.strokeStyle = "rgba(245,245,245,.92)";
    ctx.lineWidth = 1.5;
    ctx.beginPath();
    ctx.moveTo(x - 8, y);
    ctx.lineTo(x + 8, y);
    ctx.moveTo(x, y - 8);
    ctx.lineTo(x, y + 8);
    ctx.stroke();
    return;
  }
  ctx.strokeStyle = "rgba(255,255,255,.84)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(x - 13, y);
  ctx.lineTo(x - 4, y);
  ctx.moveTo(x + 4, y);
  ctx.lineTo(x + 13, y);
  ctx.moveTo(x, y - 13);
  ctx.lineTo(x, y - 4);
  ctx.moveTo(x, y + 4);
  ctx.lineTo(x, y + 13);
  ctx.stroke();
}

function drawMinecraftHud(me) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const slot = Math.max(42, Math.min(56, w / 11));
  const total = slot * 7;
  const x0 = (w - total) / 2;
  const y0 = h - slot - 16;
  ctx.save();
  ctx.textAlign = "center";
  for (let i = 0; i < 7; i++) {
    ctx.fillStyle = i === 0 ? "rgba(235,235,220,.42)" : "rgba(20,20,18,.58)";
    ctx.fillRect(x0 + i * slot, y0, slot - 2, slot - 2);
    ctx.strokeStyle = "rgba(240,240,225,.65)";
    ctx.strokeRect(x0 + i * slot, y0, slot - 2, slot - 2);
  }
  drawHudItem(x0 + slot * 0.5, y0 + slot * 0.46, "cannon", "AUTO", slot);
  drawHudItem(x0 + slot * 1.5, y0 + slot * 0.46, "flame", "AUTO", slot);
  drawHudItem(x0 + slot * 2.5, y0 + slot * 0.46, "tank", "T", slot);
  drawHudItem(x0 + slot * 3.5, y0 + slot * 0.46, "rifle", weapon(me.weapon).name.slice(0, 2), slot);
  drawHudItem(x0 + slot * 4.5, y0 + slot * 0.46, "health", me.hp, slot);
  drawHudItem(x0 + slot * 5.5, y0 + slot * 0.46, "respawn", me.respawnsLeft, slot);
  drawHudItem(x0 + slot * 6.5, y0 + slot * 0.46, "monster", (world.monsters || []).filter((m) => m.hp > 0).length, slot);
  ctx.fillStyle = "#f4f0e8";
  ctx.font = "700 13px system-ui";
  ctx.fillText("CANNON", x0 + slot * 0.5, y0 - 6);
  ctx.fillText("FLAME", x0 + slot * 1.5, y0 - 6);
  ctx.fillText("TANK", x0 + slot * 2.5, y0 - 6);
  ctx.restore();
}

function drawHudItem(cx, cy, kind, count, slot) {
  ctx.save();
  if (kind === "cannon") {
    ctx.fillStyle = "#44484a";
    ctx.fillRect(cx - slot * 0.22, cy - slot * 0.04, slot * 0.44, slot * 0.18);
    ctx.fillStyle = "#25282a";
    ctx.fillRect(cx + slot * 0.04, cy - slot * 0.18, slot * 0.3, slot * 0.1);
    ctx.fillStyle = "#a99248";
    ctx.beginPath();
    ctx.arc(cx - slot * 0.14, cy + slot * 0.18, slot * 0.07, 0, Math.PI * 2);
    ctx.arc(cx + slot * 0.14, cy + slot * 0.18, slot * 0.07, 0, Math.PI * 2);
    ctx.fill();
  } else if (kind === "flame") {
    ctx.fillStyle = "#2c2f30";
    ctx.fillRect(cx - slot * 0.16, cy - slot * 0.2, slot * 0.32, slot * 0.4);
    ctx.fillStyle = "#ff7438";
    ctx.beginPath();
    ctx.moveTo(cx, cy - slot * 0.28);
    ctx.lineTo(cx - slot * 0.12, cy - slot * 0.02);
    ctx.lineTo(cx + slot * 0.12, cy - slot * 0.02);
    ctx.fill();
  } else if (kind === "barricade") {
    ctx.fillStyle = "#8b8062";
    ctx.fillRect(cx - slot * 0.24, cy - slot * 0.18, slot * 0.48, slot * 0.36);
    ctx.strokeStyle = "#3d3728";
    ctx.beginPath();
    ctx.moveTo(cx - slot * 0.22, cy - slot * 0.16);
    ctx.lineTo(cx + slot * 0.22, cy + slot * 0.16);
    ctx.moveTo(cx + slot * 0.22, cy - slot * 0.16);
    ctx.lineTo(cx - slot * 0.22, cy + slot * 0.16);
    ctx.stroke();
  } else if (kind === "tank") {
    ctx.fillStyle = "#697b2f";
    ctx.fillRect(cx - slot * 0.28, cy - slot * 0.12, slot * 0.56, slot * 0.24);
    ctx.fillStyle = "#3b4520";
    ctx.fillRect(cx - slot * 0.2, cy + slot * 0.1, slot * 0.4, slot * 0.12);
    ctx.fillStyle = "#8b9a43";
    ctx.fillRect(cx - slot * 0.04, cy - slot * 0.24, slot * 0.18, slot * 0.15);
    ctx.fillRect(cx + slot * 0.1, cy - slot * 0.2, slot * 0.28, slot * 0.04);
  } else if (kind === "health") {
    ctx.fillStyle = "#d33434";
    ctx.beginPath();
    ctx.arc(cx - slot * 0.08, cy - slot * 0.05, slot * 0.1, 0, Math.PI * 2);
    ctx.arc(cx + slot * 0.08, cy - slot * 0.05, slot * 0.1, 0, Math.PI * 2);
    ctx.fill();
    ctx.beginPath();
    ctx.moveTo(cx - slot * 0.18, cy);
    ctx.lineTo(cx, cy + slot * 0.2);
    ctx.lineTo(cx + slot * 0.18, cy);
    ctx.fill();
  } else if (kind === "monster") {
    ctx.fillStyle = "#8f3630";
    ctx.beginPath();
    ctx.ellipse(cx, cy, slot * 0.18, slot * 0.22, 0, 0, Math.PI * 2);
    ctx.fill();
  } else {
    ctx.fillStyle = "#1c2022";
    ctx.fillRect(cx - slot * 0.23, cy - slot * 0.06, slot * 0.46, slot * 0.12);
    ctx.fillStyle = "#5d6264";
    ctx.fillRect(cx + slot * 0.1, cy - slot * 0.1, slot * 0.2, slot * 0.06);
  }
  if (count !== "") {
    ctx.fillStyle = "#fff";
    ctx.font = "700 12px system-ui";
    ctx.fillText(String(count), cx + slot * 0.22, cy + slot * 0.3);
  }
  ctx.restore();
}

function drawScopeOverlay(offset = { x: 0, y: 0 }) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const r = Math.min(w, h) * 0.36;
  const x = w / 2 + offset.x;
  const y = h / 2 + offset.y;
  ctx.save();
  ctx.fillStyle = "rgba(0,0,0,.88)";
  ctx.beginPath();
  ctx.rect(0, 0, w, h);
  ctx.arc(x, y, r * 0.84, 0, Math.PI * 2, true);
  ctx.fill();

  ctx.strokeStyle = "#020303";
  ctx.lineWidth = Math.max(24, r * 0.18);
  ctx.beginPath();
  ctx.arc(x, y, r * 0.91, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "#111";
  ctx.lineWidth = 1.4;
  ctx.beginPath();
  ctx.moveTo(x - r * 0.62, y);
  ctx.lineTo(x - r * 0.12, y);
  ctx.moveTo(x + r * 0.12, y);
  ctx.lineTo(x + r * 0.62, y);
  ctx.moveTo(x, y - r * 0.62);
  ctx.lineTo(x, y - r * 0.12);
  ctx.moveTo(x, y + r * 0.12);
  ctx.lineTo(x, y + r * 0.62);
  ctx.stroke();

  ctx.strokeStyle = "rgba(0,0,0,.18)";
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.arc(x, y, r * 0.08, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(255,255,255,.24)";
  ctx.lineWidth = 5;
  ctx.beginPath();
  ctx.arc(x, y, r * 1.01, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();
}

function drawMachineGunSight(offset = { x: 0, y: 0 }) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const x = w / 2 + offset.x;
  const y = aimCenterY() + offset.y;
  const scale = Math.min(w, h) / 620;
  ctx.save();
  ctx.fillStyle = "rgba(0,0,0,.28)";
  ctx.fillRect(0, 0, w, h);
  ctx.translate(x, y + 56 * scale);
  ctx.strokeStyle = "#070707";
  ctx.fillStyle = "#111";
  ctx.lineWidth = 12 * scale;
  ctx.beginPath();
  ctx.arc(0, -86 * scale, 70 * scale, Math.PI * 1.08, Math.PI * 1.92);
  ctx.stroke();
  ctx.fillRect(-54 * scale, -64 * scale, 108 * scale, 140 * scale);
  ctx.clearRect(-34 * scale, -136 * scale, 68 * scale, 72 * scale);
  ctx.fillStyle = "#070707";
  ctx.beginPath();
  ctx.moveTo(0, -134 * scale);
  ctx.lineTo(-13 * scale, -82 * scale);
  ctx.lineTo(13 * scale, -82 * scale);
  ctx.closePath();
  ctx.fill();
  ctx.fillStyle = "#252525";
  ctx.fillRect(-76 * scale, 44 * scale, 152 * scale, 36 * scale);
  ctx.fillStyle = "#0b0b0b";
  ctx.beginPath();
  ctx.arc(-88 * scale, 64 * scale, 18 * scale, 0, Math.PI * 2);
  ctx.arc(88 * scale, 64 * scale, 18 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.strokeStyle = "rgba(245,245,245,.72)";
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.moveTo(-18 * scale, -92 * scale);
  ctx.lineTo(18 * scale, -92 * scale);
  ctx.moveTo(0, -110 * scale);
  ctx.lineTo(0, -74 * scale);
  ctx.stroke();
  ctx.restore();
}

function drawTankSight(offset = { x: 0, y: 0 }) {
  const w = canvas.clientWidth;
  const h = canvas.clientHeight;
  const r = Math.min(w, h) * 0.34;
  const x = w / 2 + offset.x;
  const y = aimCenterY() + offset.y;
  ctx.save();
  ctx.fillStyle = "rgba(0,0,0,.86)";
  ctx.beginPath();
  ctx.rect(0, 0, w, h);
  ctx.arc(x, y, r * 0.78, 0, Math.PI * 2, true);
  ctx.fill();

  ctx.fillStyle = "#050505";
  ctx.beginPath();
  ctx.arc(x, y, r, 0, Math.PI * 2);
  ctx.arc(x, y, r * 0.72, 0, Math.PI * 2, true);
  ctx.fill();

  ctx.strokeStyle = "#111";
  ctx.lineWidth = Math.max(16, r * 0.12);
  ctx.beginPath();
  ctx.arc(x, y, r * 0.86, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(0,0,0,.92)";
  ctx.lineWidth = 1.5;
  ctx.beginPath();
  ctx.moveTo(x - r * 0.56, y);
  ctx.lineTo(x - r * 0.12, y);
  ctx.moveTo(x + r * 0.12, y);
  ctx.lineTo(x + r * 0.56, y);
  ctx.moveTo(x, y - r * 0.56);
  ctx.lineTo(x, y - r * 0.12);
  ctx.moveTo(x, y + r * 0.12);
  ctx.lineTo(x, y + r * 0.56);
  ctx.stroke();

  ctx.strokeStyle = "rgba(0,0,0,.24)";
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.arc(x, y, r * 0.09, 0, Math.PI * 2);
  ctx.stroke();

  ctx.fillStyle = "#111";
  ctx.fillRect(x - r * 1.05, y - r * 0.14, r * 0.18, r * 0.28);
  ctx.fillRect(x + r * 0.87, y - r * 0.14, r * 0.18, r * 0.28);
  ctx.restore();
}

function drawHeldWeapon(w, active, aiming, offset = { x: 0, y: 0 }) {
  const scale = Math.min(canvas.clientWidth / 560, canvas.clientHeight / 420);
  const x = canvas.clientWidth * 0.5 + (aiming ? offset.x : 0);
  const targetY = aimCenterY() + (aiming ? offset.y : 0);
  const y = aiming ? targetY + 166 * scale : canvas.clientHeight - 58 * scale + (active ? 8 * scale : 0);
  ctx.save();
  ctx.translate(x, y);
  drawArms(scale, active, aiming);
  drawRealHeldWeapon(w, scale, active, aiming, targetY - y);
  ctx.restore();
}

function drawRealHeldWeapon(w, scale, active, aiming, aimY) {
  const img = weaponImages.get(w.id);
  if (!img?.complete || !img.naturalWidth) {
    drawForwardHeldWeapon(w, scale, active, aiming, aimY);
    return;
  }
  if (aiming) {
    if (w.id === "laser") {
      drawLaserSight(scale, active, aimY);
      return;
    }
    if (w.id === "guidedMissile") {
      drawGuidedMissileSight(scale, active, aimY);
      return;
    }
    if (w.id === "grenadeLauncher" || w.id === "autoGrenadeLauncher") {
      drawGrenadeLauncherSight(scale, active, aimY, w.id === "autoGrenadeLauncher");
      return;
    }
    if (w.id === "shotgun") {
      drawShotgunSight(scale, active, aimY);
      return;
    }
    if (usesRearIronSight(w)) {
      drawRearSightWeapon(w, scale, active, aimY);
      return;
    }
    drawAimedWeaponPhoto(w, img, scale, active, aimY);
    return;
  }
  const recoil = active ? 10 * scale : 0;
  const muzzleX = 145 * scale;
  const muzzleY = -118 * scale;
  const width = Math.min(canvas.clientWidth * 0.72, img.naturalWidth * scale * 2.25);
  const height = width * (img.naturalHeight / img.naturalWidth);
  const tipRatio = w.id === "grenade" || w.id === "smoke" ? 0.5 : 0.92;
  const gripRatio = w.id === "grenade" || w.id === "smoke" ? 0.5 : 0.36;
  const gunX = muzzleX - width * tipRatio;
  const gunY = muzzleY - height * 0.42;

  ctx.save();
  ctx.translate(0, recoil);
  ctx.globalAlpha = 0.98;
  ctx.drawImage(img, gunX, gunY, width, height);
  drawPhotoHands(scale, gunX + width * gripRatio, gunY + height * 0.62 + recoil, aiming);
  if (active) {
    ctx.fillStyle = "rgba(255,215,100,.62)";
    ctx.beginPath();
    ctx.arc(muzzleX + 9 * scale, muzzleY - 2 * scale, 24 * scale, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawShotgunSight(scale, active, aimY) {
  const recoil = active ? 10 * scale : 0;
  const beadY = aimY - recoil;
  ctx.save();
  ctx.translate(0, recoil);

  const receiver = ctx.createLinearGradient(-90 * scale, 0, 90 * scale, 0);
  receiver.addColorStop(0, "#090a0b");
  receiver.addColorStop(0.45, "#34383b");
  receiver.addColorStop(0.55, "#44494c");
  receiver.addColorStop(1, "#08090a");
  ctx.fillStyle = receiver;
  ctx.beginPath();
  ctx.moveTo(-94 * scale, 148 * scale);
  ctx.quadraticCurveTo(-82 * scale, 42 * scale, -28 * scale, beadY + 35 * scale);
  ctx.lineTo(28 * scale, beadY + 35 * scale);
  ctx.quadraticCurveTo(82 * scale, 42 * scale, 94 * scale, 148 * scale);
  ctx.closePath();
  ctx.fill();

  const barrel = ctx.createLinearGradient(-28 * scale, 0, 28 * scale, 0);
  barrel.addColorStop(0, "#08090a");
  barrel.addColorStop(0.48, "#2d3133");
  barrel.addColorStop(0.58, "#454a4c");
  barrel.addColorStop(1, "#070808");
  ctx.fillStyle = barrel;
  ctx.beginPath();
  ctx.moveTo(-29 * scale, 62 * scale);
  ctx.lineTo(-7 * scale, beadY + 7 * scale);
  ctx.quadraticCurveTo(0, beadY - 2 * scale, 7 * scale, beadY + 7 * scale);
  ctx.lineTo(29 * scale, 62 * scale);
  ctx.closePath();
  ctx.fill();

  ctx.strokeStyle = "rgba(255,255,255,.13)";
  ctx.lineWidth = 2 * scale;
  ctx.beginPath();
  ctx.moveTo(-18 * scale, 54 * scale);
  ctx.lineTo(-4 * scale, beadY + 13 * scale);
  ctx.moveTo(18 * scale, 54 * scale);
  ctx.lineTo(4 * scale, beadY + 13 * scale);
  ctx.stroke();

  ctx.fillStyle = "#6ee35d";
  ctx.shadowColor = "rgba(110,227,93,.8)";
  ctx.shadowBlur = 6 * scale;
  ctx.beginPath();
  ctx.arc(0, beadY, 3.4 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.shadowBlur = 0;
  ctx.restore();
}

function drawLaserSight(scale, active, aimY) {
  const recoil = active ? 7 * scale : 0;
  const sightY = aimY - recoil;
  const windowW = 150 * scale;
  const windowH = 104 * scale;
  const frame = 13 * scale;
  ctx.save();
  ctx.translate(0, recoil);

  const receiver = ctx.createLinearGradient(-86 * scale, 0, 86 * scale, 0);
  receiver.addColorStop(0, "#07090a");
  receiver.addColorStop(0.48, "#353a3d");
  receiver.addColorStop(0.55, "#454b4e");
  receiver.addColorStop(1, "#060708");
  ctx.fillStyle = receiver;
  roundRect(-88 * scale, sightY + windowH * 0.46, 176 * scale, 118 * scale, 10 * scale);
  ctx.fill();

  roundRect(-windowW / 2, sightY - windowH / 2, windowW, windowH, 12 * scale);
  ctx.strokeStyle = "#0a0c0e";
  ctx.lineWidth = frame;
  ctx.stroke();
  ctx.strokeStyle = "rgba(126,137,142,.78)";
  ctx.lineWidth = 3 * scale;
  ctx.stroke();

  ctx.strokeStyle = "#ff183c";
  ctx.fillStyle = "#ff3150";
  ctx.shadowColor = "#ff002f";
  ctx.shadowBlur = 12 * scale;
  ctx.lineWidth = 2.4 * scale;
  ctx.beginPath();
  ctx.arc(0, sightY, 17 * scale, 0, Math.PI * 2);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(-27 * scale, sightY);
  ctx.lineTo(-9 * scale, sightY);
  ctx.moveTo(27 * scale, sightY);
  ctx.lineTo(9 * scale, sightY);
  ctx.moveTo(0, sightY - 27 * scale);
  ctx.lineTo(0, sightY - 9 * scale);
  ctx.moveTo(0, sightY + 27 * scale);
  ctx.lineTo(0, sightY + 9 * scale);
  ctx.stroke();
  ctx.beginPath();
  ctx.arc(0, sightY, 3.2 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.shadowBlur = 0;

  ctx.fillStyle = "#121619";
  roundRect(-29 * scale, sightY + windowH * 0.5 + 3 * scale, 58 * scale, 62 * scale, 5 * scale);
  ctx.fill();
  ctx.restore();
}

function drawGuidedMissileSight(scale, active, aimY) {
  const recoil = active ? 9 * scale : 0;
  const sightY = aimY - recoil;
  const radius = 72 * scale;
  ctx.save();
  ctx.translate(0, recoil);

  const launcher = ctx.createLinearGradient(-110 * scale, 0, 110 * scale, 0);
  launcher.addColorStop(0, "#171b13");
  launcher.addColorStop(0.48, "#62694e");
  launcher.addColorStop(0.58, "#777d5d");
  launcher.addColorStop(1, "#12150f");
  ctx.fillStyle = launcher;
  roundRect(-105 * scale, sightY + 69 * scale, 210 * scale, 154 * scale, 22 * scale);
  ctx.fill();
  ctx.fillStyle = "#171a14";
  roundRect(-45 * scale, sightY + 112 * scale, 90 * scale, 112 * scale, 12 * scale);
  ctx.fill();

  ctx.strokeStyle = "#030404";
  ctx.lineWidth = 18 * scale;
  ctx.beginPath();
  ctx.arc(0, sightY, radius * 1.08, 0, Math.PI * 2);
  ctx.stroke();
  ctx.strokeStyle = "rgba(104,112,105,.78)";
  ctx.lineWidth = 3 * scale;
  ctx.beginPath();
  ctx.arc(0, sightY, radius * 1.19, 0, Math.PI * 2);
  ctx.stroke();

  ctx.strokeStyle = "rgba(10,12,11,.9)";
  ctx.lineWidth = 1.3 * scale;
  ctx.beginPath();
  ctx.moveTo(-radius * 0.82, sightY);
  ctx.lineTo(-radius * 0.06, sightY);
  ctx.moveTo(radius * 0.06, sightY);
  ctx.lineTo(radius * 0.82, sightY);
  ctx.moveTo(0, sightY - radius * 0.82);
  ctx.lineTo(0, sightY - radius * 0.06);
  ctx.moveTo(0, sightY + radius * 0.06);
  ctx.lineTo(0, sightY + radius * 0.82);
  ctx.stroke();
  ctx.beginPath();
  ctx.arc(0, sightY, 3.5 * scale, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();
}

function drawGrenadeLauncherSight(scale, active, aimY, automatic) {
  const recoil = active ? 11 * scale : 0;
  const sightY = aimY - recoil;
  const railTop = sightY - 104 * scale;
  const railBottom = sightY + 78 * scale;
  ctx.save();
  ctx.translate(0, recoil);

  const receiver = ctx.createLinearGradient(-105 * scale, 0, 105 * scale, 0);
  receiver.addColorStop(0, "#080a09");
  receiver.addColorStop(0.42, automatic ? "#3f443f" : "#343934");
  receiver.addColorStop(0.58, automatic ? "#515650" : "#464b45");
  receiver.addColorStop(1, "#070807");
  ctx.fillStyle = receiver;
  roundRect(-102 * scale, sightY + 67 * scale, 204 * scale, 132 * scale, 20 * scale);
  ctx.fill();
  ctx.fillStyle = "#121512";
  roundRect(-38 * scale, sightY + 126 * scale, 76 * scale, 96 * scale, 12 * scale);
  ctx.fill();

  ctx.strokeStyle = "#111411";
  ctx.lineWidth = 14 * scale;
  ctx.lineJoin = "round";
  ctx.beginPath();
  ctx.moveTo(-45 * scale, railBottom);
  ctx.lineTo(-34 * scale, railTop);
  ctx.lineTo(34 * scale, railTop);
  ctx.lineTo(45 * scale, railBottom);
  ctx.stroke();

  ctx.strokeStyle = "rgba(122,132,119,.72)";
  ctx.lineWidth = 2 * scale;
  ctx.beginPath();
  ctx.moveTo(-39 * scale, railBottom);
  ctx.lineTo(-29 * scale, railTop + 4 * scale);
  ctx.moveTo(39 * scale, railBottom);
  ctx.lineTo(29 * scale, railTop + 4 * scale);
  ctx.stroke();

  const rungOffsets = [-76, -38, 0, 38, 72];
  ctx.strokeStyle = "#181c18";
  ctx.lineWidth = 8 * scale;
  for (const offset of rungOffsets) {
    const y = sightY + offset * scale;
    const half = (30 + Math.abs(offset) * 0.05) * scale;
    ctx.beginPath();
    ctx.moveTo(-half, y);
    ctx.lineTo(-9 * scale, y);
    ctx.lineTo(0, y + 10 * scale);
    ctx.lineTo(9 * scale, y);
    ctx.lineTo(half, y);
    ctx.stroke();
  }

  ctx.fillStyle = "rgba(220,224,211,.86)";
  ctx.font = `${Math.max(9, 10 * scale)}px system-ui`;
  ctx.textAlign = "center";
  ctx.fillText("2", -50 * scale, sightY - 35 * scale);
  ctx.fillText("2", 50 * scale, sightY - 35 * scale);
  ctx.fillText("1", -50 * scale, sightY + 42 * scale);
  ctx.fillText("1", 50 * scale, sightY + 42 * scale);

  ctx.fillStyle = "#050605";
  ctx.beginPath();
  ctx.arc(0, railBottom + 12 * scale, 25 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.strokeStyle = "rgba(112,120,108,.7)";
  ctx.lineWidth = 3 * scale;
  ctx.stroke();
  ctx.restore();
}

function usesRearIronSight(w) {
  return ![
    "longshot",
    "grenade",
    "smoke",
    "grenadeLauncher",
    "autoGrenadeLauncher",
    "c4",
    "laser",
    "shotgun",
    "guidedMissile",
  ].includes(w.id);
}

function drawAimedWeaponPhoto(w, img, scale, active, aimY) {
  const recoil = active ? 8 * scale : 0;
  const width = Math.min(canvas.clientWidth * 0.62, img.naturalWidth * scale * 2.05);
  const height = width * (img.naturalHeight / img.naturalWidth);
  const gunX = -width * 0.52;
  const gunY = Math.min(-height * 0.58, aimY + 26 * scale) + recoil;

  ctx.save();
  ctx.globalAlpha = 0.99;
  ctx.drawImage(img, gunX, gunY, width, height);
  drawPhotoHands(scale, gunX + width * 0.38, gunY + height * 0.68, true);
  if (active) {
    ctx.fillStyle = "rgba(255,215,100,.62)";
    ctx.beginPath();
    ctx.arc(gunX + width * 0.94, gunY + height * 0.43, 20 * scale, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawRearSightWeapon(w, scale, active, aimY) {
  const recoil = active ? 8 * scale : 0;
  const muzzleY = aimY - recoil;
  ctx.save();
  ctx.translate(0, recoil);

  const body = w.id === "longshot" ? "#121a14" : "#111315";
  const metal = w.color || "#4d5154";
  ctx.fillStyle = "rgba(0,0,0,.34)";
  ctx.beginPath();
  ctx.ellipse(0, 116 * scale, 100 * scale, 22 * scale, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#b78961";
  ctx.beginPath();
  ctx.ellipse(-48 * scale, 72 * scale, 42 * scale, 34 * scale, -0.18, 0, Math.PI * 2);
  ctx.ellipse(48 * scale, 72 * scale, 42 * scale, 34 * scale, 0.18, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = "rgba(75,43,25,.35)";
  ctx.fillRect(-70 * scale, 66 * scale, 48 * scale, 9 * scale);
  ctx.fillRect(22 * scale, 66 * scale, 52 * scale, 9 * scale);

  ctx.fillStyle = "#1d2226";
  roundRect(-46 * scale, 38 * scale, 92 * scale, 96 * scale, 24 * scale);
  ctx.fill();
  ctx.fillStyle = body;
  roundRect(-34 * scale, -18 * scale, 68 * scale, 102 * scale, 18 * scale);
  ctx.fill();
  ctx.fillStyle = metal;
  roundRect(-22 * scale, -112 * scale, 44 * scale, 132 * scale, 12 * scale);
  ctx.fill();
  ctx.fillStyle = "#050606";
  roundRect(-7 * scale, muzzleY + 14 * scale, 14 * scale, -muzzleY - 102 * scale, 6 * scale);
  ctx.fill();

  if (w.id === "longshot") {
    ctx.fillStyle = "#080909";
    ctx.beginPath();
    ctx.ellipse(0, muzzleY + 8 * scale, 19 * scale, 12 * scale, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.strokeStyle = "rgba(230,230,220,.78)";
    ctx.lineWidth = 5 * scale;
    ctx.beginPath();
    ctx.arc(0, muzzleY + 56 * scale, 42 * scale, 0, Math.PI * 2);
    ctx.stroke();
    ctx.fillStyle = "#010101";
    ctx.beginPath();
    ctx.arc(0, muzzleY + 56 * scale, 29 * scale, 0, Math.PI * 2);
    ctx.fill();
  } else {
    ctx.fillStyle = "#060707";
    roundRect(-54 * scale, muzzleY + 40 * scale, 108 * scale, 112 * scale, 10 * scale);
    ctx.fill();
    ctx.fillStyle = "#171a1d";
    roundRect(-32 * scale, muzzleY + 78 * scale, 64 * scale, 56 * scale, 8 * scale);
    ctx.fill();
    ctx.strokeStyle = "#050505";
    ctx.lineWidth = 10 * scale;
    ctx.beginPath();
    ctx.arc(-29 * scale, muzzleY + 31 * scale, 38 * scale, Math.PI * 0.73, Math.PI * 1.6);
    ctx.stroke();
    ctx.beginPath();
    ctx.arc(29 * scale, muzzleY + 31 * scale, 38 * scale, Math.PI * 1.4, Math.PI * 2.27);
    ctx.stroke();
    ctx.fillStyle = "#050505";
    roundRect(-8 * scale, muzzleY + 23 * scale, 16 * scale, 54 * scale, 4 * scale);
    ctx.fill();
    ctx.fillStyle = "#111";
    roundRect(-20 * scale, muzzleY + 76 * scale, 40 * scale, 38 * scale, 5 * scale);
    ctx.fill();
    ctx.strokeStyle = "rgba(255,255,255,.12)";
    ctx.lineWidth = 2 * scale;
    for (let i = -2; i <= 2; i++) {
      ctx.beginPath();
      ctx.moveTo(i * 7 * scale, muzzleY + 82 * scale);
      ctx.lineTo(i * 7 * scale, muzzleY + 107 * scale);
      ctx.stroke();
    }
    ctx.strokeStyle = "rgba(5,5,5,.98)";
    ctx.lineWidth = 4 * scale;
    ctx.beginPath();
    ctx.moveTo(-42 * scale, muzzleY + 152 * scale);
    ctx.lineTo(42 * scale, muzzleY + 152 * scale);
    ctx.stroke();
    ctx.fillStyle = "rgba(245,245,232,.88)";
    ctx.beginPath();
    ctx.arc(0, muzzleY + 19 * scale, 3.5 * scale, 0, Math.PI * 2);
    ctx.fill();
  }

  if (active) {
    ctx.fillStyle = "rgba(255,215,100,.62)";
    ctx.beginPath();
    ctx.arc(0, muzzleY - 16 * scale, 25 * scale, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawPhotoHands(scale, gripX, gripY, aiming) {
  ctx.save();
  ctx.fillStyle = "#b78961";
  ctx.strokeStyle = "rgba(42,24,15,.58)";
  ctx.lineWidth = 1.5 * scale;
  const spread = aiming ? 34 : 54;
  ctx.beginPath();
  ctx.ellipse(gripX - spread * scale, gripY, 29 * scale, 19 * scale, -0.18, 0, Math.PI * 2);
  ctx.ellipse(gripX + spread * scale, gripY + 3 * scale, 31 * scale, 20 * scale, 0.16, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "rgba(50,31,22,.32)";
  ctx.fillRect(gripX - (spread + 13) * scale, gripY - 3 * scale, 34 * scale, 6 * scale);
  ctx.fillRect(gripX + (spread - 18) * scale, gripY, 38 * scale, 6 * scale);
  ctx.restore();
}

function drawPhotoScope(muzzleY, scale) {
  ctx.save();
  ctx.strokeStyle = "rgba(235,235,220,.7)";
  ctx.lineWidth = 3 * scale;
  ctx.beginPath();
  ctx.arc(0, muzzleY + 58 * scale, 32 * scale, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();
}

function drawPhotoIronSight(muzzleY, scale) {
  ctx.save();
  ctx.strokeStyle = "rgba(12,12,12,.94)";
  ctx.lineWidth = 4 * scale;
  ctx.beginPath();
  ctx.moveTo(0, muzzleY + 8 * scale);
  ctx.lineTo(0, muzzleY + 36 * scale);
  ctx.moveTo(-16 * scale, muzzleY + 34 * scale);
  ctx.lineTo(16 * scale, muzzleY + 34 * scale);
  ctx.stroke();
  ctx.fillStyle = "rgba(235,235,220,.82)";
  ctx.beginPath();
  ctx.arc(0, muzzleY + 4 * scale, 3.5 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function drawForwardHeldWeapon(w, scale, active, aiming, aimY) {
  const recoil = active ? 10 * scale : 0;
  ctx.save();
  ctx.translate(0, recoil);
  const muzzleY = aiming ? aimY - recoil : -198 * scale;
  const barrelTop = muzzleY + 12 * scale;
  const barrelBottom = aiming ? Math.min(-44 * scale, muzzleY + 104 * scale) : -102 * scale;
  const body = w.id === "longshot" ? "#172019" : "#151719";
  const metal = w.color || "#4d5154";
  ctx.fillStyle = "rgba(0,0,0,.36)";
  ctx.beginPath();
  ctx.ellipse(0, (aiming ? 64 : 84) * scale, (aiming ? 70 : 92) * scale, 24 * scale, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = body;
  roundRect(-40 * scale, (aiming ? 2 : -10) * scale, 80 * scale, 112 * scale, 18 * scale);
  ctx.fill();
  ctx.fillStyle = metal;
  roundRect(-24 * scale, (aiming ? -118 : -108) * scale, 48 * scale, 126 * scale, 12 * scale);
  ctx.fill();
  ctx.fillStyle = "#070808";
  roundRect(-9 * scale, aiming ? barrelTop : -178 * scale, 18 * scale, aiming ? barrelBottom - barrelTop : 96 * scale, 8 * scale);
  ctx.fill();
  ctx.fillStyle = "#0b0c0d";
  ctx.beginPath();
  ctx.ellipse(0, aiming ? muzzleY : -178 * scale, 18 * scale, 10 * scale, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#b78961";
  ctx.beginPath();
  ctx.ellipse(-38 * scale, (aiming ? 54 : 42) * scale, 28 * scale, 20 * scale, -0.15, 0, Math.PI * 2);
  ctx.ellipse(38 * scale, (aiming ? 54 : 42) * scale, 28 * scale, 20 * scale, 0.15, 0, Math.PI * 2);
  ctx.fill();

  if (w.id === "longshot") {
    ctx.fillStyle = "#090a0a";
    ctx.strokeStyle = "rgba(230,230,220,.38)";
    ctx.lineWidth = 4 * scale;
    ctx.beginPath();
    ctx.ellipse(0, (aiming ? -42 : -72) * scale, aiming ? 54 * scale : 48 * scale, aiming ? 40 * scale : 36 * scale, 0, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
    ctx.fillStyle = "#010101";
    ctx.beginPath();
    ctx.ellipse(0, (aiming ? -42 : -72) * scale, aiming ? 38 * scale : 34 * scale, aiming ? 28 * scale : 25 * scale, 0, 0, Math.PI * 2);
    ctx.fill();
  } else {
    drawIronSight(scale);
  }

  if (active) {
    ctx.fillStyle = "rgba(255,215,100,.62)";
    ctx.beginPath();
    ctx.arc(0, aiming ? muzzleY - 22 * scale : -218 * scale, 26 * scale, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawArms(scale, active, aiming) {
  const recoil = active ? 8 * scale : 0;
  ctx.save();
  ctx.translate(0, recoil);
  ctx.fillStyle = "#20252a";
  ctx.strokeStyle = "rgba(0,0,0,.55)";
  ctx.lineWidth = 2 * scale;
  roundedLimb((aiming ? -96 : -145) * scale, (aiming ? 46 : 8) * scale, 128 * scale, 42 * scale, aiming ? -0.06 : -0.2);
  roundedLimb((aiming ? -8 : 10) * scale, (aiming ? 45 : 0) * scale, 160 * scale, 46 * scale, aiming ? 0.06 : 0.16);
  ctx.fillStyle = "#1b1f23";
  roundedLimb((aiming ? -78 : -135) * scale, (aiming ? 74 : 36) * scale, 96 * scale, 24 * scale, aiming ? -0.04 : -0.16);
  roundedLimb((aiming ? 20 : 34) * scale, (aiming ? 74 : 35) * scale, 110 * scale, 25 * scale, aiming ? 0.04 : 0.18);
  ctx.restore();
}

function drawHands(scale, width, height, aiming) {
  ctx.save();
  ctx.fillStyle = "#b78961";
  ctx.strokeStyle = "rgba(42,24,15,.62)";
  ctx.lineWidth = 1.5 * scale;
  ctx.beginPath();
  ctx.ellipse(-width * (aiming ? 0.08 : 0.16), height * (aiming ? 0.14 : 0.05), 28 * scale, 18 * scale, aiming ? -0.06 : -0.2, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
  ctx.beginPath();
  ctx.ellipse(width * (aiming ? 0.08 : 0.14), height * (aiming ? 0.14 : 0.04), 31 * scale, 20 * scale, aiming ? 0.06 : 0.18, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "rgba(60,35,22,.35)";
  ctx.fillRect(-width * (aiming ? 0.13 : 0.2), height * (aiming ? 0.12 : 0.02), 34 * scale, 6 * scale);
  ctx.fillRect(width * (aiming ? 0.03 : 0.09), height * (aiming ? 0.12 : 0.02), 42 * scale, 6 * scale);
  ctx.restore();
}

function drawScopeBody(scale, active, aiming) {
  const y = aiming ? -8 * scale : active ? -86 * scale : -54 * scale;
  ctx.save();
  ctx.fillStyle = "#0c0e0f";
  ctx.strokeStyle = "rgba(220,220,205,.35)";
  ctx.lineWidth = 3 * scale;
  ctx.beginPath();
  ctx.ellipse(0, y, 42 * scale, 31 * scale, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = "#030404";
  ctx.beginPath();
  ctx.ellipse(0, y, 30 * scale, 22 * scale, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function drawIronSight(scale) {
  ctx.save();
  ctx.strokeStyle = "rgba(10,10,10,.92)";
  ctx.lineWidth = 5 * scale;
  ctx.beginPath();
  ctx.moveTo(0, -54 * scale);
  ctx.lineTo(0, -22 * scale);
  ctx.moveTo(-18 * scale, -24 * scale);
  ctx.lineTo(18 * scale, -24 * scale);
  ctx.stroke();
  ctx.fillStyle = "rgba(235,235,220,.78)";
  ctx.beginPath();
  ctx.arc(0, -58 * scale, 3.5 * scale, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function roundedLimb(x, y, w, h, angle) {
  ctx.save();
  ctx.translate(x + w / 2, y + h / 2);
  ctx.rotate(angle);
  ctx.beginPath();
  ctx.roundRect(-w / 2, -h / 2, w, h, h / 2);
  ctx.fill();
  ctx.stroke();
  ctx.restore();
}

function drawMiniMap(me) {
  const s = Math.min(0.13, (canvas.clientWidth * 0.32) / world.width, (canvas.clientHeight * 0.36) / world.height);
  const pad = 12;
  ctx.save();
  ctx.translate(pad, canvas.clientHeight - world.height * s - pad);
  ctx.fillStyle = "rgba(0,0,0,.38)";
  ctx.fillRect(0, 0, world.width * s, world.height * s);
  if (world.map === "rooftops" && world.features) {
    ctx.fillStyle = "rgba(190,196,184,.22)";
    for (const roof of world.features.roofs || []) ctx.fillRect(roof.x * s, roof.y * s, roof.w * s, roof.h * s);
    if (world.features.bridge) {
      const b = world.features.bridge;
      ctx.fillStyle = "#8b7256";
      ctx.fillRect(b.x * s, b.y * s, b.w * s, b.h * s);
      ctx.strokeStyle = "#c2aa80";
      ctx.beginPath();
      ctx.moveTo(b.x * s, b.y * s);
      ctx.lineTo((b.x + b.w) * s, b.y * s);
      ctx.moveTo(b.x * s, (b.y + b.h) * s);
      ctx.lineTo((b.x + b.w) * s, (b.y + b.h) * s);
      ctx.stroke();
    }
  }
  if (world.map === "desert" && world.features) {
    ctx.fillStyle = "rgba(218,185,118,.22)";
    ctx.fillRect(90 * s, 90 * s, 1020 * s, 600 * s);
    ctx.fillStyle = "rgba(210,204,184,.45)";
    for (const h of world.features.hangars || []) ctx.fillRect(h.x * s, h.y * s, h.w * s, h.h * s);
    ctx.fillStyle = "rgba(160,117,68,.55)";
    for (const t of world.features.tents || []) ctx.fillRect(t.x * s, t.y * s, t.w * s, t.h * s);
    ctx.fillStyle = "#8a7354";
    for (const c of world.features.crates || []) ctx.fillRect((c.x - 10) * s, (c.y - 10) * s, 20 * s, 20 * s);
  }
  if (world.map === "warehouse" && world.features) {
    ctx.strokeStyle = "#e3ad27";
    ctx.lineWidth = 2;
    for (const rail of world.features.rails || []) ctx.strokeRect(rail.x * s, rail.y * s, rail.w * s, rail.h * s);
    ctx.fillStyle = "rgba(31,95,168,.65)";
    for (const storage of world.features.storage || []) ctx.fillRect(storage.x * s, storage.y * s, storage.w * s, storage.h * s);
    ctx.fillStyle = "#c6c9c3";
    for (const column of world.features.columns || []) ctx.fillRect((column.x - 8) * s, (column.y - 8) * s, 16 * s, 16 * s);
  }
  if (world.map === "forest" && world.features) {
    ctx.fillStyle = "rgba(28,100,48,.24)";
    ctx.fillRect(80 * s, 80 * s, 1040 * s, 620 * s);
    if (world.features.treehouse) {
      const t = world.features.treehouse;
      ctx.fillStyle = "#7a4b2a";
      ctx.fillRect(t.x * s, t.y * s, t.w * s, t.h * s);
    }
    if (world.features.stream) {
      const st = world.features.stream;
      ctx.fillStyle = "rgba(99,160,152,.7)";
      ctx.fillRect(st.x * s, st.y * s, st.w * s, st.h * s);
    }
    ctx.fillStyle = "#4b301f";
    for (const trunk of world.features.trunks || []) ctx.fillRect((trunk.x - 8) * s, (trunk.y - 8) * s, 16 * s, 16 * s);
  }
  if (world.map === "island" && world.features) {
    ctx.fillStyle = "rgba(42,137,166,.55)";
    ctx.fillRect(0, 0, world.width * s, world.height * s);
    ctx.fillStyle = "rgba(215,191,121,.82)";
    ctx.beginPath();
    ctx.arc((world.width / 2) * s, (world.height / 2) * s, 1480 * s, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "rgba(65,137,69,.78)";
    ctx.beginPath();
    ctx.arc((world.width / 2) * s, (world.height / 2) * s, 1370 * s, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = "rgba(130,92,54,.76)";
    for (const hut of world.features.huts || []) ctx.fillRect(hut.x * s, hut.y * s, hut.w * s, hut.h * s);
    ctx.fillStyle = "#f0c35d";
    for (const floor of world.features.floors || []) ctx.fillRect((floor.x - 6) * s, (floor.y - 6) * s, 12 * s, 12 * s);
    ctx.fillStyle = "rgba(48,174,196,.8)";
    for (const lagoon of world.features.lagoons || []) {
      ctx.beginPath();
      ctx.ellipse((lagoon.x + lagoon.w / 2) * s, (lagoon.y + lagoon.h / 2) * s, (lagoon.w / 2) * s, (lagoon.h / 2) * s, 0, 0, Math.PI * 2);
      ctx.fill();
    }
    if (world.safetyCircle) {
      ctx.strokeStyle = "#f3f0df";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(world.safetyCircle.x * s, world.safetyCircle.y * s, world.safetyCircle.radius * s, 0, Math.PI * 2);
      ctx.stroke();
      ctx.strokeStyle = "rgba(255,80,80,.8)";
      ctx.lineWidth = 1;
      ctx.strokeRect(0, 0, world.width * s, world.height * s);
    }
  }
  if (world.map === "fort" && world.features) {
    ctx.fillStyle = "rgba(78,133,68,.3)";
    ctx.fillRect(80 * s, 80 * s, 1040 * s, 620 * s);
    ctx.fillStyle = "rgba(28,12,44,.78)";
    if (world.features.void) {
      const v = world.features.void;
      ctx.fillRect(v.x * s, v.y * s, v.w * s, v.h * s);
    }
    ctx.fillStyle = "rgba(137,132,112,.34)";
    if (world.features.courtyard) {
      const c = world.features.courtyard;
      ctx.fillRect(c.x * s, c.y * s, c.w * s, c.h * s);
    }
    ctx.fillStyle = "rgba(52,136,170,.72)";
    for (const moat of world.features.moat || []) ctx.fillRect(moat.x * s, moat.y * s, moat.w * s, moat.h * s);
    ctx.fillStyle = "rgba(48,31,22,.88)";
    for (const trench of world.features.trenches || []) ctx.fillRect(trench.x * s, trench.y * s, trench.w * s, trench.h * s);
    for (const trap of world.traps || []) {
      if (!trap.active) continue;
      ctx.fillStyle = "#f0c35d";
      ctx.strokeStyle = "#211710";
      ctx.beginPath();
      ctx.arc(trap.x * s, trap.y * s, 6 * s, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();
    }
    ctx.fillStyle = "rgba(178,170,143,.52)";
    for (const walk of world.features.battlements || []) ctx.fillRect(walk.x * s, walk.y * s, walk.w * s, walk.h * s);
    ctx.fillStyle = "#c0b8a0";
    for (const walk of world.features.battlements || []) {
      const horizontal = walk.w >= walk.h;
      const count = Math.max(3, Math.floor((horizontal ? walk.w : walk.h) / 44));
      for (let i = 0; i < count; i++) {
        const px = horizontal ? walk.x + i * (walk.w / count) + 6 : walk.x + 6;
        const py = horizontal ? walk.y + 4 : walk.y + i * (walk.h / count) + 6;
        ctx.fillRect(px * s, py * s, (horizontal ? 22 : 30) * s, (horizontal ? 14 : 22) * s);
      }
    }
    ctx.fillStyle = "#a89d83";
    for (const stair of world.features.stairs || []) {
      ctx.fillRect(stair.x * s, stair.y * s, stair.w * s, stair.h * s);
      ctx.strokeStyle = "rgba(57,49,39,.65)";
      for (let i = 1; i < 5; i++) {
        ctx.beginPath();
        ctx.moveTo(stair.x * s, (stair.y + (stair.h / 5) * i) * s);
        ctx.lineTo((stair.x + stair.w) * s, (stair.y + (stair.h / 5) * i) * s);
        ctx.stroke();
      }
    }
    ctx.fillStyle = "rgba(116,72,55,.6)";
    for (const dirt of world.features.dirt || []) ctx.fillRect(dirt.x * s, dirt.y * s, dirt.w * s, dirt.h * s);
    ctx.fillStyle = "#8d8574";
    for (const tower of world.features.towers || []) ctx.fillRect((tower.x - 18) * s, (tower.y - 18) * s, 36 * s, 36 * s);
    ctx.fillStyle = "#756a56";
    for (const barrack of world.features.barracks || []) ctx.fillRect(barrack.x * s, barrack.y * s, barrack.w * s, barrack.h * s);
    ctx.fillStyle = "#6b5a41";
    for (const crate of world.features.crates || []) ctx.fillRect((crate.x - 10) * s, (crate.y - 10) * s, 20 * s, 20 * s);
    ctx.fillStyle = "#b3312b";
    for (const flag of world.features.flags || []) ctx.fillRect((flag.x - 4) * s, (flag.y - 14) * s, 18 * s, 10 * s);
  }
  for (const wall of world.walls) {
    ctx.fillStyle = wall.kind === "moat" ? "rgba(52,136,170,.82)" : "#677064";
    ctx.fillRect(wall.x * s, wall.y * s, wall.w * s, wall.h * s);
  }
  for (const block of world.buildBlocks || []) {
    ctx.fillStyle = block.kind === "cannon" ? "#4f5355" : block.kind === "flame" ? "#ff7438" : "#8b8062";
    ctx.fillRect(block.x * s, block.y * s, block.w * s, block.h * s);
  }
  for (const c4 of world.placedC4 || []) {
    ctx.fillStyle = "#f6d365";
    ctx.strokeStyle = "#271b12";
    ctx.beginPath();
    ctx.rect((c4.x - 5) * s, (c4.y - 5) * s, 10 * s, 10 * s);
    ctx.fill();
    ctx.stroke();
  }
  for (const wire of world.tripwires || []) {
    if (!wire.active) continue;
    ctx.strokeStyle = "rgba(255,45,69,.92)";
    ctx.lineWidth = Math.max(1.5, 3 * s);
    ctx.beginPath();
    ctx.moveTo(wire.ax * s, wire.ay * s);
    ctx.lineTo(wire.bx * s, wire.by * s);
    ctx.stroke();
  }
  for (const box of world.supplyDrops || []) {
    ctx.fillStyle = "#d42b2b";
    ctx.strokeStyle = "#fff";
    ctx.beginPath();
    ctx.rect((box.x - 8) * s, (box.y - 8) * s, 16 * s, 16 * s);
    ctx.fill();
    ctx.stroke();
  }
  for (const p of world.players) {
    ctx.fillStyle = p.id === myId ? "#fff" : p.color;
    ctx.beginPath();
    ctx.arc(p.x * s, p.y * s, 4, 0, Math.PI * 2);
    ctx.fill();
  }
  for (const monster of world.monsters || []) {
    if (monster.hp <= 0) continue;
    ctx.fillStyle = monster.color || "#d8483c";
    ctx.beginPath();
    ctx.arc(monster.x * s, monster.y * s, 4.5, 0, Math.PI * 2);
    ctx.fill();
  }
  for (const tank of world.tanks || []) {
    if (tank.hp <= 0) continue;
    ctx.fillStyle = tank.driver === myId ? "#f3f0df" : "#7f923d";
    ctx.fillRect((tank.x - 18) * s, (tank.y - 12) * s, 36 * s, 24 * s);
    ctx.strokeStyle = "#15180f";
    ctx.strokeRect((tank.x - 18) * s, (tank.y - 12) * s, 36 * s, 24 * s);
  }
  for (const gun of world.machineGuns || []) {
    if (gun.hp <= 0) continue;
    ctx.fillStyle = gun.gunner === myId ? "#f3f0df" : "#15191a";
    ctx.fillRect((gun.x - 10) * s, (gun.y - 5) * s, 20 * s, 10 * s);
    ctx.strokeStyle = "#caa45c";
    ctx.beginPath();
    ctx.moveTo(gun.x * s, gun.y * s);
    ctx.lineTo((gun.x + Math.cos(gun.angle) * 30) * s, (gun.y + Math.sin(gun.angle) * 30) * s);
    ctx.stroke();
  }
  ctx.strokeStyle = "#fff";
  ctx.beginPath();
  ctx.moveTo(me.x * s, me.y * s);
  ctx.lineTo((me.x + Math.cos(me.angle) * 50) * s, (me.y + Math.sin(me.angle) * 50) * s);
  ctx.stroke();
  ctx.restore();
}

function drawSpectator() {
  resizeCanvas();
  ctx.fillStyle = "#202820";
  ctx.fillRect(0, 0, canvas.clientWidth, canvas.clientHeight);
  ctx.fillStyle = "#f1f3ee";
  ctx.font = "24px system-ui";
  ctx.textAlign = "center";
  ctx.fillText("1v1 room is full", canvas.clientWidth / 2, canvas.clientHeight / 2 - 16);
  ctx.font = "16px system-ui";
  ctx.fillText("You can watch, or close one player device and refresh.", canvas.clientWidth / 2, canvas.clientHeight / 2 + 18);
}

function drawLoadout() {
  loadoutEl.innerHTML = "";
  for (const w of weapons) {
    const card = document.createElement("div");
    card.className = "weapon";
    card.dataset.weapon = w.id;
    card.setAttribute("role", "button");
    card.tabIndex = 0;
    const mini = document.createElement("canvas");
    mini.width = 180;
    mini.height = 48;
    const label = document.createElement("span");
    label.textContent = w.name;
    card.append(mini, label);
    const choose = () => switchWeaponById(w.id);
    card.addEventListener("click", choose);
    card.addEventListener("keydown", (event) => {
      if (event.key === "Enter" || event.key === " ") choose();
    });
    loadoutEl.append(card);
    const g = mini.getContext("2d");
    const img = weaponImages.get(w.id);
    if (img?.complete && img.naturalWidth) {
      fitImage(g, img, 0, 0, mini.width, mini.height);
    } else {
      g.translate(12, 15);
      drawWeaponShape(0, 0, w, 1, g);
    }
  }
  const me = world?.players?.find((p) => p.id === myId);
  if (me) updateActiveWeapon(me);
}

function updateActiveWeapon(me) {
  for (const card of loadoutEl.querySelectorAll(".weapon")) {
    card.classList.toggle("active", card.dataset.weapon === me.weapon);
    const selected = weapon(card.dataset.weapon);
    const locked = !canUseToolbarWeapon(me, selected);
    card.classList.toggle("locked", locked);
    card.setAttribute("aria-disabled", String(locked));
  }
}

function canUseToolbarWeapon(me, selected) {
  if (world?.map === "island") return Boolean(me?.foundWeapons?.includes(selected.id));
  if (!selected.shopItem) return true;
  return Boolean(me?.inventory?.includes(selected.shopItem));
}

function weapon(id) {
  if (!id) return { name: "Unarmed", color: "#ddd", id: "none" };
  return weapons.find((w) => w.id === id) || weapons[0] || { name: "Rifle", color: "#ddd", id: "scout" };
}

function drawWorldWeapon(x, y, scale, w) {
  const img = weaponImages.get(w.id);
  ctx.save();
  ctx.translate(x, y);
  if (img?.complete && img.naturalWidth) {
    const width = 135 * scale;
    const height = width * (img.naturalHeight / img.naturalWidth);
    ctx.drawImage(img, 0, 0, width, height);
  } else {
    ctx.scale(scale, scale);
    drawWeaponShape(0, 0, w, 1);
  }
  ctx.restore();
}

function drawForwardWeaponIcon(x, y, scale, w) {
  ctx.save();
  ctx.translate(x, y);
  ctx.scale(scale, scale);
  ctx.fillStyle = "rgba(0,0,0,.42)";
  ctx.beginPath();
  ctx.ellipse(0, 52, 46, 11, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = w.color || "#555";
  roundRect(-20, -36, 40, 74, 8);
  ctx.fill();
  ctx.fillStyle = "#111";
  roundRect(-7, -82, 14, 58, 5);
  ctx.fill();
  ctx.fillStyle = "#b78961";
  ctx.beginPath();
  ctx.ellipse(-23, 28, 16, 11, -0.2, 0, Math.PI * 2);
  ctx.ellipse(23, 28, 16, 11, 0.2, 0, Math.PI * 2);
  ctx.fill();
  if (w.id === "longshot") {
    ctx.fillStyle = "#070808";
    ctx.beginPath();
    ctx.ellipse(0, -18, 26, 19, 0, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function roundRect(x, y, w, h, r) {
  ctx.beginPath();
  ctx.roundRect(x, y, w, h, r);
}

function preloadWeaponImages() {
  for (const w of weapons) {
    if (!w.image || weaponImages.has(w.id)) continue;
    const img = new Image();
    img.onload = drawLoadout;
    img.src = w.image;
    weaponImages.set(w.id, img);
  }
}

function fitImage(g, img, x, y, w, h) {
  g.clearRect(x, y, w, h);
  const scale = Math.min(w / img.naturalWidth, h / img.naturalHeight) * 0.94;
  const dw = img.naturalWidth * scale;
  const dh = img.naturalHeight * scale;
  g.drawImage(img, x + (w - dw) / 2, y + (h - dh) / 2, dw, dh);
}

function drawWeaponShape(x, y, w, scale = 1, g = ctx) {
  g.save();
  g.translate(x, y);
  g.scale(scale, scale);
  g.fillStyle = w.color;
  g.strokeStyle = "#111";
  g.lineWidth = 2;
  if (w.id === "grenade") {
    g.fillRect(12, 3, 22, 28);
    g.beginPath();
    g.arc(23, 16, 15, 0, Math.PI * 2);
    g.fill();
    g.stroke();
    g.strokeRect(18, -7, 16, 10);
  } else if (w.id === "smoke") {
    g.fillRect(12, 0, 24, 34);
    g.fillStyle = "#eef1ea";
    g.fillRect(12, 9, 24, 8);
    g.strokeRect(12, 0, 24, 34);
    g.beginPath();
    g.arc(24, -3, 9, 0, Math.PI * 1.5);
    g.stroke();
  } else {
    const long = w.id === "longshot";
    const stock = w.id === "scout" ? "#9b542d" : "#1d2024";
    g.fillStyle = stock;
    g.fillRect(0, 12, 22, 11);
    g.fillStyle = w.color;
    g.fillRect(20, 8, long ? 74 : 58, 13);
    g.fillStyle = "#101317";
    g.fillRect(long ? 86 : 72, 11, long ? 52 : 34, 5);
    g.fillRect(40, 21, 10, 24);
    if (long) {
      g.fillRect(44, 0, 35, 8);
      g.fillRect(52, -6, 8, 13);
    } else {
      g.fillRect(52, 21, 16, 24);
    }
    g.strokeRect(20, 8, long ? 74 : 58, 13);
  }
  g.restore();
}

function setupPad(id, setter, resetValue) {
  const el = document.querySelector(id);
  const knob = el.querySelector("span");
  let activePointer = null;
  const reset = () => {
    activePointer = null;
    setter(resetValue);
    knob.style.transform = "translate(0, 0)";
  };
  el.addEventListener("pointerdown", (e) => {
    activePointer = e.pointerId;
    el.setPointerCapture(e.pointerId);
    update(e);
  });
  el.addEventListener("pointermove", update);
  el.addEventListener("pointerup", reset);
  el.addEventListener("pointercancel", reset);
  function update(e) {
    if (activePointer !== e.pointerId) return;
    const r = el.getBoundingClientRect();
    const dx = e.clientX - (r.left + r.width / 2);
    const dy = e.clientY - (r.top + r.height / 2);
    const len = Math.hypot(dx, dy) || 1;
    const mag = Math.min(1, len / Math.max(34, r.width * 0.38));
    const v = { x: (dx / len) * mag, y: (dy / len) * mag };
    setter(v);
    knob.style.transform = `translate(${v.x * r.width * 0.27}px, ${v.y * r.height * 0.27}px)`;
  }
}

window.addEventListener("keydown", (e) => {
  if (e.code === "Escape") {
    setMenu(gameMenu.hidden);
    return;
  }
  if (!e.repeat && e.code === "KeyE") sendBuild("place", "cannon");
  if (!e.repeat && e.code === "KeyF") sendBuild("place", "flame");
  if (!e.repeat && e.code === "KeyC") sendBuild("place", "barricade");
  if (!e.repeat && e.code === "KeyR") sendBuild("break");
  if (!e.repeat && e.code === "KeyT") toggleTank();
  if (!e.repeat && e.code === "KeyY") toggleMachineGun();
  if (!e.repeat && /^Digit[2-7]$/.test(e.code)) switchWeapon(Number(e.code.slice(5)) - 2);
  if (e.code === "KeyQ" && !keys.has("KeyQ")) aimLocked = !aimLocked;
  keys.add(e.code);
});
window.addEventListener("keyup", (e) => {
  keys.delete(e.code);
  if (!isAiming()) aimOffset = { x: 0, y: 0 };
});
canvas.addEventListener("pointerdown", (e) => {
  canvas.setPointerCapture(e.pointerId);
  aimOffset = { x: 0, y: 0 };
  if (isBuildTapMode()) {
    placeTapBlock();
    firing = false;
    return;
  }
  canvas.requestPointerLock?.();
  firing = true;
});
canvas.addEventListener("pointermove", (e) => {
  aimOffset = { x: 0, y: 0 };
  if (document.pointerLockElement !== canvas && canvas.hasPointerCapture(e.pointerId)) {
    updateMouseLook(e.movementX, e.movementY);
  }
});
canvas.addEventListener("pointerleave", () => {
  if (!isAiming()) aimOffset = { x: 0, y: 0 };
});
canvas.addEventListener("pointerup", () => {
  firing = false;
  lookTurn = 0;
});
canvas.addEventListener("pointercancel", () => {
  firing = false;
  lookTurn = 0;
});
document.addEventListener("mousemove", (e) => {
  if (document.pointerLockElement !== canvas) return;
  updateMouseLook(e.movementX, e.movementY);
});
document.addEventListener("pointerlockchange", () => {
  if (document.pointerLockElement !== canvas) lookTurn = 0;
});
document.addEventListener("visibilitychange", () => {
  if (document.hidden) {
    clearTimeout(reconnectTimer);
    keys.clear();
    touchMove = { x: 0, y: 0 };
    touchLook = { x: 0, y: 0 };
    socket?.close();
    return;
  }
  connect();
});
document.querySelector("#fireBtn").addEventListener("pointerdown", () => firing = true);
document.querySelector("#fireBtn").addEventListener("pointerup", () => firing = false);
document.querySelector("#fireBtn").addEventListener("pointercancel", () => firing = false);
const aimBtn = document.querySelector("#aimBtn");
aimBtn.addEventListener("click", () => {
  aimLocked = !aimLocked;
  aimBtn.classList.toggle("active", aimLocked);
  if (!aimLocked) aimOffset = { x: 0, y: 0 };
});
document.querySelector("#mainMenuBtn").addEventListener("click", () => setMenu(true));
vehicleBtn.addEventListener("click", handleIslandAction);
document.querySelector("#turretBtn").addEventListener("click", toggleMachineGun);
nameEl.addEventListener("change", () => socket?.send(JSON.stringify({ type: "name", name: nameEl.value })));
mapSelect.addEventListener("change", () => joinMap(mapSelect.value));
aiToggle.addEventListener("change", () => {
  socket?.send(JSON.stringify({ type: "ai", enabled: aiToggle.checked }));
});

function sendBuild(mode, item = "cannon") {
  if (!socket || socket.readyState !== WebSocket.OPEN || world?.map !== "fort") return;
  socket.send(JSON.stringify({ type: "build", mode, item }));
}

function switchWeapon(index) {
  const next = weapons[index];
  if (!next || !socket || socket.readyState !== WebSocket.OPEN) return;
  const me = world?.players?.find((p) => p.id === myId);
  if (me && !canUseToolbarWeapon(me, next)) {
    if (world?.map === "island") showToast(`Find ${next.name} on the island first`);
    else {
      showToast(`Buy ${next.name} in the shop first`);
      setMenu(true);
    }
    return;
  }
  if (me) {
    pendingWeapon = { id: next.id };
    me.weapon = next.id;
    updateActiveWeapon(me);
  }
  socket.send(JSON.stringify({ type: "weapon", weapon: next.id }));
  showToast(`Switched to ${next.name}`);
}

function switchWeaponById(id) {
  const index = weapons.findIndex((item) => item.id === id);
  switchWeapon(index);
}

function toggleTank() {
  if (!socket || socket.readyState !== WebSocket.OPEN) return;
  socket.send(JSON.stringify({ type: "tank" }));
}

function toggleIslandHouseFloor() {
  if (!socket || socket.readyState !== WebSocket.OPEN) return;
  socket.send(JSON.stringify({ type: "build", mode: "place", item: "cannon" }));
}

function handleIslandAction() {
  const me = world?.players?.find((p) => p.id === myId);
  if (!me) return;
  if (world?.map === "island") {
    if (me.tankId) {
      toggleTank();
      return;
    }
    const nearVehicle = (world.tanks || []).some((tank) => tank.hp > 0 && Math.hypot(tank.x - me.x, tank.y - me.y) < 82);
    if (nearVehicle) {
      toggleTank();
      return;
    }
    const nearHouse = (world.features?.floors || []).some((spot) => Math.hypot(spot.x - me.x, spot.y - me.y) < 92);
    if (nearHouse) {
      toggleIslandHouseFloor();
      return;
    }
    showToast("Move closer to a vehicle or stairs");
    return;
  }
  toggleTank();
}

function toggleMachineGun() {
  if (!socket || socket.readyState !== WebSocket.OPEN) return;
  socket.send(JSON.stringify({ type: "machineGun" }));
}

function isBuildTapMode() {
  return world?.map === "fort" && world.gameStarted && (world.buildPhaseLeft || 0) > 0;
}

function placeTapBlock() {
  const now = Date.now();
  if (now - lastTapBuildAt < 220) return;
  lastTapBuildAt = now;
  sendBuild("place", "cannon");
}

async function copyInvite() {
  const link = currentInviteLink();
  await navigator.clipboard.writeText(link);
  showToast("Invite link copied");
}

copyBtn.addEventListener("click", copyInvite);
menuCopy.addEventListener("click", copyInvite);
menuBtn.addEventListener("click", () => setMenu(true));
closeMenu.addEventListener("click", () => setMenu(false));
gameMenu.addEventListener("click", (e) => {
  if (e.target === gameMenu) setMenu(false);
});
for (const button of gameMenu.querySelectorAll("[data-map]")) {
  button.addEventListener("click", () => {
    joinMap(button.dataset.map);
  });
}
for (const button of gameMenu.querySelectorAll("[data-shop]")) {
  button.addEventListener("click", () => {
    if (!socket || socket.readyState !== WebSocket.OPEN) return;
    socket.send(JSON.stringify({ type: "buy", item: button.dataset.shop }));
  });
}
joinLink.textContent = currentInviteLink();
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker.register("/sw.js").catch(() => {});
  });
}
setMenu(false);
document.body.classList.add("intro-active");
let introSeconds = 3;
const introTimer = setInterval(() => {
  introSeconds--;
  introCountdown.textContent = String(Math.max(0, introSeconds));
  if (introSeconds > 0) return;
  clearInterval(introTimer);
  introCover.classList.add("leaving");
  setTimeout(() => {
    introCover.hidden = true;
    document.body.classList.remove("intro-active");
    setMenu(true);
  }, 700);
}, 1000);

setupPad("#movePad", (v) => touchMove = v, { x: 0, y: 0 });
setupPad("#aimPad", (v) => {
  touchLook = v;
  if (Math.abs(v.x) > 0.02 || Math.abs(v.y) > 0.02) aimOffset = { x: 0, y: 0 };
}, { x: 0, y: 0 });
setInterval(sendInput, 1000 / 30);
connect();
draw();
