<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D Obstacle Run</title>
  <style>
    * { box-sizing: border-box; touch-action: none; }
    body {
      margin: 0;
      overflow: hidden;
      background: #87ceeb;
      font-family: sans-serif;
    }
    #hud {
      position: fixed;
      top: 16px;
      left: 0;
      width: 100%;
      text-align: center;
      pointer-events: none;
      z-index: 10;
    }
    #dist {
      font-size: 36px;
      font-weight: 900;
      color: #111;
      text-shadow: 0 2px 0 rgba(255,255,255,0.7);
    }
    #sub {
      font-size: 14px;
      font-weight: bold;
      color: #222;
      margin-top: 4px;
    }
    #overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.55);
      display: none;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      color: #fff;
      z-index: 20;
    }
    #overlay button {
      margin-top: 16px;
      padding: 14px 28px;
      font-size: 18px;
      font-weight: bold;
      border: none;
      border-radius: 12px;
      background: #ff9800;
      color: #111;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div id="hud">
    <div id="dist">0 m</div>
    <div id="sub">リング: <span id="rings">0</span> ／ 左右キー or ドラッグで移動</div>
  </div>

  <div id="overlay">
    <h2 id="overTitle">GAME OVER</h2>
    <p id="resultText"></p>
    <button id="retryBtn">もう一回</button>
  </div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js"
      }
    }
  </script>

  <script type="module">
    import * as THREE from "three";

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    scene.fog = new THREE.Fog(0x87ceeb, 25, 85);

    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 120);
    camera.position.set(0, 6, 9);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    const hemi = new THREE.HemisphereLight(0xffffff, 0x4b7c34, 1.1);
    scene.add(hemi);

    const dirLight = new THREE.DirectionalLight(0xffffff, 1.0);
    dirLight.position.set(10, 20, 10);
    dirLight.castShadow = true;
    scene.add(dirLight);

    const trackWidth = 10;
    const groundGeo = new THREE.PlaneGeometry(trackWidth, 200);
    const groundMat = new THREE.MeshStandardMaterial({ color: 0x5da832 });
    const ground = new THREE.Mesh(groundGeo, groundMat);
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    const fenceMat = new THREE.MeshStandardMaterial({ color: 0x7c4a21 });
    for (const side of [-1, 1]) {
      const rail = new THREE.Mesh(new THREE.BoxGeometry(0.25, 0.8, 200), fenceMat);
      rail.position.set(side * (trackWidth / 2 + 0.2), 0.4, 0);
      scene.add(rail);
    }

    const player = new THREE.Group();
    const body = new THREE.Mesh(
      new THREE.CapsuleGeometry(0.35, 0.7, 6, 12),
      new THREE.MeshStandardMaterial({ color: 0x2979ff })
    );
    body.position.y = 0.7;
    body.castShadow = true;
    const head = new THREE.Mesh(
      new THREE.SphereGeometry(0.28, 12, 12),
      new THREE.MeshStandardMaterial({ color: 0xffcc99 })
    );
    head.position.y = 1.45;
    head.castShadow = true;
    player.add(body, head);
    scene.add(player);

    const obstacles = [];
    const rings = [];

    function spawnRow(zPos) {
      const laneX = (Math.random() - 0.5) * (trackWidth - 2.2);
      const kind = Math.random();

      if (kind < 0.45) {
        // 丸太
        const log = new THREE.Mesh(
          new THREE.CylinderGeometry(0.42, 0.42, 3.2, 12),
          new THREE.MeshStandardMaterial({ color: 0x6d3b1e })
        );
        log.rotation.z = Math.PI / 2;
        log.position.set(laneX, 0.42, zPos);
        log.castShadow = true;
        scene.add(log);
        obstacles.push({ mesh: log, r: 0.75, hit: false });
      } else if (kind < 0.8) {
        // 干し草ロールっぽい円柱
        const hay = new THREE.Mesh(
          new THREE.CylinderGeometry(0.85, 0.85, 1.1, 14),
          new THREE.MeshStandardMaterial({ color: 0xd9a441 })
        );
        hay.rotation.x = Math.PI / 2;
        hay.position.set(laneX, 0.85, zPos);
        hay.castShadow = true;
        scene.add(hay);
        obstacles.push({ mesh: hay, r: 0.95, hit: false });
      } else {
        // 岩
        const rock = new THREE.Mesh(
          new THREE.DodecahedronGeometry(0.75, 0),
          new THREE.MeshStandardMaterial({ color: 0x7a7f85 })
        );
        rock.position.set(laneX, 0.65, zPos);
        rock.castShadow = true;
        scene.add(rock);
        obstacles.push({ mesh: rock, r: 0.85, hit: false });
      }

      if (Math.random
