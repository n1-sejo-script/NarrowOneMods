// ==UserScript==
// @name         Narrow One Rain Only
// @namespace    narrow-one-rain-only
// @version      1.0
// @author       N1|ֆ𝔢𝔧𝔬
// @description  Rain that stops at roofs, wet ground with reflections. F2: settings, F8: rain, F4: everything.
// @match        https://narrow.one/*
// @match        https://*.narrow.one/*
// @exclude      https://classic.narrow.one/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(() => {
  'use strict';

  // ---- Touches ----
  const MENU_KEY = 'F2';
  const TOGGLE_KEY = 'F4';
  const RAIN_KEY = 'F8';

  const MAX_DROPS = 8000;
  const STORE = 'narrowOneRainOnly';
  const LOG = (...a) => console.log('[Rain]', ...a);

  let show = true;
  const DEFAULTS = { rain: true, drops: 50, wet: 80, mirror: true, strength: 70 };
  const saved = { ...DEFAULTS };
  try {
    const old = JSON.parse(localStorage.getItem(STORE) || '{}');
    for (const k of Object.keys(DEFAULTS)) {
      if (typeof old[k] === typeof DEFAULTS[k]) saved[k] = old[k];
    }
  } catch (e) {}
  const save = () => {
    try { localStorage.setItem(STORE, JSON.stringify(saved)); } catch (e) {}
  };

  // Uniforms partagés par tous les matériaux
  const shared = {
    rainTime: { value: 0 },
    rainWet: { value: 0 },
    rainTex: { value: null },
    rainMatrix: { value: null },
    rainPlane: { value: 0 },
    rainMirror: { value: 0 },
  };

  const live = new Set();
  let renderer = null, hooked = null;
  const scenes = [];
  const done = new WeakSet();

  // Capture des scènes et du renderer (Three.js devtools)
  const previous = window.__THREE_DEVTOOLS__;
  window.__THREE_DEVTOOLS__ = {
    dispatchEvent(event) {
      try { if (previous && previous.dispatchEvent) previous.dispatchEvent(event); } catch (e) {}
      const scene = event && event.detail;
      if (scene && scene.isScene) scenes.push(new WeakRef(scene));
      else if (scene && scene.shadowMap && scene.domElement && scene.properties) renderer = scene;
    },
  };

  function baseClass(object, flag) {
    for (let p = Object.getPrototypeOf(object); p; p = Object.getPrototypeOf(p)) {
      if (Object.prototype.hasOwnProperty.call(p, flag)) return p.constructor;
    }
    return object.constructor;
  }

  // ---- Géométrie de la carte ----
  function readTriangles(meshes) {
    let vertices = 0, corners = 0;
    for (const { geometry: g } of meshes) {
      vertices += g.attributes.position.count;
      corners += g.index ? g.index.count : g.attributes.position.count;
    }
    const X = new Float32Array(vertices), Y = new Float32Array(vertices), Z = new Float32Array(vertices);
    const T = new Uint32Array(corners);
    let v = 0, t = 0;
    for (const mesh of meshes) {
      const g = mesh.geometry, pos = g.attributes.position, index = g.index;
      const e = mesh.matrixWorld.elements;
      for (let i = 0; i < pos.count; i++) {
        const x = pos.getX(i), y = pos.getY(i), z = pos.getZ(i);
        X[v + i] = e[0] * x + e[4] * y + e[8] * z + e[12];
        Y[v + i] = e[1] * x + e[5] * y + e[9] * z + e[13];
        Z[v + i] = e[2] * x + e[6] * y + e[10] * z + e[14];
      }
      const count = index ? index.count : pos.count;
      for (let i = 0; i < count; i++) T[t + i] = v + (index ? index.getX(i) : i);
      v += pos.count;
      t += count;
    }
    return { X, Y, Z, T, faces: Math.floor(corners / 3) };
  }

  // Grille des hauteurs : la pluie ne tombe pas sous les toits
  function makeRoofGrid({ X, Y, Z, T, faces }) {
    let x0 = Infinity, x1 = -Infinity, z0 = Infinity, z1 = -Infinity;
    for (let i = 0; i < X.length; i++) {
      if (X[i] < x0) x0 = X[i];
      if (X[i] > x1) x1 = X[i];
      if (Z[i] < z0) z0 = Z[i];
      if (Z[i] > z1) z1 = Z[i];
    }
    const rx = Math.min(120, Math.max(30, (x1 - x0) / 2)) + 5;
    const rz = Math.min(120, Math.max(30, (z1 - z0) / 2)) + 5;
    const mx = (x0 + x1) / 2, mz = (z0 + z1) / 2;
    const left = mx - rx, back = mz - rz;
    const cell = Math.max(0.35, Math.sqrt((4 * rx * rz) / 250000));
    const W = Math.ceil((2 * rx) / cell), H = Math.ceil((2 * rz) / cell);
    const top = new Float32Array(W * H).fill(-1e9);

    for (let f = 0; f < faces; f++) {
      const a = T[f * 3], b = T[f * 3 + 1], c = T[f * 3 + 2];
      const ax = (X[a] - left) / cell - 0.5, az = (Z[a] - back) / cell - 0.5;
      const bx = (X[b] - left) / cell - 0.5, bz = (Z[b] - back) / cell - 0.5;
      const cx = (X[c] - left) / cell - 0.5, cz = (Z[c] - back) / cell - 0.5;
      const d = (bz - cz) * (ax - cx) + (cx - bx) * (az - cz);
      if (Math.abs(d) < 1e-9) continue;
      const i0 = Math.max(0, Math.ceil(Math.min(ax, bx, cx)));
      const i1 = Math.min(W - 1, Math.floor(Math.max(ax, bx, cx)));
      const j0 = Math.max(0, Math.ceil(Math.min(az, bz, cz)));
      const j1 = Math.min(H - 1, Math.floor(Math.max(az, bz, cz)));
      for (let j = j0; j <= j1; j++) {
        for (let i = i0; i <= i1; i++) {
          const u = ((bz - cz) * (i - cx) + (cx - bx) * (j - cz)) / d;
          const v = ((cz - az) * (i - cx) + (ax - cx) * (j - cz)) / d;
          if (u < -1e-6 || v < -1e-6 || u + v > 1 + 1e-6) continue;
          const y = u * Y[a] + v * Y[b] + (1 - u - v) * Y[c];
          const n = j * W + i;
          if (y > top[n]) top[n] = y;
        }
      }
    }
    return { top, W, H, cell, left, back };
  }

  // Hauteur de sol dominante autour de la caméra : c'est là qu'on place le miroir
  function groundLevel(grid, x, y, z) {
    const bins = new Map();
    const r = Math.ceil(12 / grid.cell);
    const ci = Math.floor((x - grid.left) / grid.cell), cj = Math.floor((z - grid.back) / grid.cell);
    let best = null;
    for (let j = Math.max(0, cj - r); j < Math.min(grid.H, cj + r); j += 2) {
      for (let i = Math.max(0, ci - r); i < Math.min(grid.W, ci + r); i += 2) {
        const h = grid.top[j * grid.W + i];
        if (h < -1e8 || h > y - 0.4) continue;
        const k = Math.round(h * 5);
        let bin = bins.get(k);
        if (!bin) bins.set(k, (bin = { n: 0, sum: 0 }));
        bin.n++;
        bin.sum += h;
        if (!best || bin.n > best.n) best = bin;
      }
    }
    return best ? best.sum / best.n : null;
  }

  // ---- Gouttes ----
   const RAIN_VERTEX = `
    attribute vec2 corner;
    attribute vec3 column;
    attribute vec2 seed;
    uniform float rainTime;
    varying float vNsPluie;
    varying vec2 vUv;
    varying float vAge;    // -1 : goutte qui tombe, 0 à 1 : éclaboussure
    varying float vRand;
    void main() {
      float low = cameraPosition.y - 7.0;
      float y = low + mod(seed.x * 18.0 - rainTime * seed.y - low, 18.0);
      float age = (column.z - y) / (seed.y * 0.22);
      bool splash = age >= 0.0 && age < 1.0;
      vec3 p = vec3(column.x, splash ? column.z + 0.02 : y, column.y);
      vec3 toCam = cameraPosition - p;
      float d = length(toCam);
      vec3 side = normalize(cross(vec3(0.0, 1.0, 0.0), toCam) + vec3(0.00001, 0.0, 0.0));
      vRand = fract(seed.x * 91.7);
      vUv = corner;
      vAge = splash ? age : -1.0;
      float near = smoothstep(0.6, 2.0, d);
      if (splash) {
        p += side * corner.x * (0.12 + 0.07 * vRand);
        p.y += corner.y * (0.09 + 0.07 * vRand);
        vNsPluie = near * (1.0 - smoothstep(10.0, 18.0, d));
      } else {
        p.y += corner.y * 0.55;
        p += side * corner.x * max(0.006, d * 0.0011);
        vNsPluie = near * (1.0 - smoothstep(12.0, 21.0, d)) * (1.0 - 0.6 * corner.y);
      }
      gl_Position = !splash && y < column.z ? vec4(2.0, 2.0, 2.0, 1.0) : projectionMatrix * viewMatrix * vec4(p, 1.0);
    }`;

  const RAIN_FRAGMENT = `
    varying float vNsPluie;
    varying vec2 vUv;
    varying float vAge;
    varying float vRand;
    void main() {
      if (vAge < 0.0) {
        gl_FragColor = vec4(0.75, 0.83, 1.0, vNsPluie * 0.55);
        return;
      }
      // petites gouttes qui rebondissent en arc
      float alpha = 0.0;
      for (int i = 0; i < 5; i++) {
        float k = float(i);
        float r = fract(vRand * (13.0 + k * 7.0));
        float dir = (k - 2.0) * 0.4 + (r - 0.5) * 0.3;
        vec2 drop = vec2(dir * vAge, 0.08 + (0.4 + 0.5 * r) * 4.0 * vAge * (1.0 - vAge));
        vec2 q = (vUv - drop) * vec2(1.0, 0.65);
        alpha = max(alpha, 1.0 - smoothstep(0.03, 0.09, length(q)));
      }
      alpha *= (1.0 - vAge) * vNsPluie * 0.85;
      if (alpha < 0.01) discard;
      gl_FragColor = vec4(0.85, 0.9, 1.0, alpha);
    }`;
  // ---- Textures WebGL branchées dans Three.js ----
  function wrapTexture(handle) {
    const texture = { isTexture: true, version: 0 };
    const properties = renderer.properties.get(texture);
    properties.__webglTexture = handle;
    properties.__webglInit = true;
    properties.__version = 0;
    return texture;
  }

  function newTexture(gl, filter) {
    const handle = gl.createTexture();
    renderer.state.activeTexture(gl.TEXTURE0);
    renderer.state.bindTexture(gl.TEXTURE_2D, handle);
    for (const p of [gl.TEXTURE_MIN_FILTER, gl.TEXTURE_MAG_FILTER]) gl.texParameteri(gl.TEXTURE_2D, p, filter);
    for (const p of [gl.TEXTURE_WRAP_S, gl.TEXTURE_WRAP_T]) gl.texParameteri(gl.TEXTURE_2D, p, gl.CLAMP_TO_EDGE);
    return handle;
  }

  function makeRoofTexture(grid) {
    if (!renderer || !renderer.capabilities.isWebGL2) return null;
    const gl = renderer.getContext(), handle = newTexture(gl, gl.NEAREST);
    gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
    gl.pixelStorei(gl.UNPACK_PREMULTIPLY_ALPHA_WEBGL, false);
    gl.pixelStorei(gl.UNPACK_ALIGNMENT, 4);
    const heights = grid.top.map((h) => Math.max(-9999, h));
    gl.texImage2D(gl.TEXTURE_2D, 0, gl.R32F, grid.W, grid.H, 0, gl.RED, gl.FLOAT, heights);
    renderer.state.bindTexture(gl.TEXTURE_2D, null);
    return {
      texture: wrapTexture(handle),
      area: [grid.left, grid.back, grid.cell, 0],
      size: [grid.W, grid.H],
      free: () => gl.deleteTexture(handle),
    };
  }

  // ---- Sol mouillé ----
  const WET_CODE = `
    uniform float rainWet;
    uniform float rainTime;
    uniform float rainPlane;
    uniform float rainMirror;
    uniform mat4 rainMatrix;
    uniform sampler2D rainTex;
    uniform highp sampler2D rainRoof;
    uniform vec4 rainArea;
    uniform vec2 rainSize;
    float rainMix = 0.0;
    vec3 rainReflected = vec3(0.0);

    float rainHash(vec2 p) { return fract(sin(dot(mod(p, 289.0), vec2(127.1, 311.7))) * 43758.5453); }
    float rainNoise(vec2 p) {
      vec2 i = floor(p), f = fract(p);
      f = f * f * (3.0 - 2.0 * f);
      return mix(mix(rainHash(i), rainHash(i + vec2(1.0, 0.0)), f.x),
                 mix(rainHash(i + vec2(0.0, 1.0)), rainHash(i + vec2(1.0, 1.0)), f.x), f.y);
    }
    // ronds dans l'eau : placés au hasard, ils changent de place à chaque impact
    vec3 rainRings(vec2 p) {
      vec2 base = floor(p - 0.5);
      vec3 sum = vec3(0.0);
      for (int j = 0; j < 2; j++) {
        for (int i = 0; i < 2; i++) {
          vec2 cell = base + vec2(float(i), float(j));
          float h = rainHash(cell);
          float time = rainTime * (0.9 + h * 0.8) + h * 7.0;
          float t = fract(time);
          vec2 turn = cell + mod(floor(time), 61.0) * vec2(17.0, 31.0);
          if (rainHash(turn + 5.3) < 0.3) continue;
          vec2 q = p - cell - vec2(rainHash(turn), rainHash(turn + 9.1));
          float d = length(q);
          float size = 0.22 + 0.22 * rainHash(turn + 2.7);
          float ring = (1.0 - smoothstep(0.0, 0.045, abs(d - t * size))) * (1.0 - t) * (1.0 - t);
          sum += vec3(q / max(d, 0.001) * ring, ring);
        }
      }
      return sum;
    }
    vec3 rainRipple(vec2 p) {
      vec3 a = rainRings(p);
      vec3 b = rainRings(mat2(0.8, 0.6, -0.6, 0.8) * p * 1.37 + 23.4);
      b.xy = mat2(0.8, -0.6, 0.6, 0.8) * b.xy;
      return (a + b) * 0.7;
    }
    float rainOpen(vec2 cell, float y) {
      if (cell.x < 0.0 || cell.y < 0.0 || cell.x >= rainSize.x || cell.y >= rainSize.y) return 1.0;
      return step(texture2D(rainRoof, (cell + 0.5) / rainSize).r - 0.8, y);
    }
    vec3 applyRain(vec3 col) {
      vec3 n = normalize(cross(dFdx(worldPos.xyz), dFdy(worldPos.xyz)));
      float wet = smoothstep(0.7, 0.95, n.y) * rainWet;
      if (wet <= 0.0) return col;
      vec3 raw = col / max(colorMultiplier, vec3(0.01));
      if (raw.b < 0.6 && raw.b > raw.r * 1.4 && raw.b > raw.g * 1.2) return col; // eau du jeu
      vec2 at = (worldPos.xz - rainArea.xy) / rainArea.z - 0.5;
      vec2 cell = floor(at), f = at - cell;
      wet *= mix(
        mix(rainOpen(cell, worldPos.y), rainOpen(cell + vec2(1.0, 0.0), worldPos.y), f.x),
        mix(rainOpen(cell + vec2(0.0, 1.0), worldPos.y), rainOpen(cell + vec2(1.0, 1.0), worldPos.y), f.x), f.y);

      vec3 toCam = cameraPosition - worldPos.xyz;
      float dist = length(toCam);
      float fres = pow(1.0 - clamp(toCam.y / max(dist, 0.001), 0.0, 1.0), 3.0);
      float puddle = smoothstep(0.35, 0.65, rainNoise(worldPos.xz * 0.35));
      vec3 ripple = rainRipple(worldPos.xz * 1.6) * (1.0 - smoothstep(8.0, 20.0, dist));
      float gloss = wet * mix(0.45, 1.0, puddle);

      col *= 1.0 - 0.35 * wet;
      col = mix(col, vec3(0.42, 0.5, 0.66) * colorMultiplier, gloss * fres * 0.3);
      col += vec3(0.16, 0.19, 0.24) * ripple.z * wet * colorMultiplier;

      // miroir, seulement sur le sol à la bonne hauteur
      vec4 rp = rainMatrix * vec4(worldPos.x, rainPlane, worldPos.z, 1.0);
      if (rainMirror > 0.0 && rp.w > 0.0) {
        vec2 uv = rp.xy / rp.w + ripple.xy * 0.012;
        if (uv.x > 0.0 && uv.x < 1.0 && uv.y > 0.0 && uv.y < 1.0) {
          float level = 1.0 - smoothstep(0.2, 0.6, abs(worldPos.y - rainPlane));
          rainMix = clamp(rainMirror * gloss * level * mix(0.25, 1.0, fres), 0.0, 1.0);
          rainReflected = texture2D(rainTex, uv).rgb;
        }
      }
      return col;
    }
  `;

  const originals = new WeakMap(), copies = new WeakMap();
  function coverWithRain(mesh, Material, roof) {
    if (!roof) return;
    if (!originals.has(mesh)) originals.set(mesh, mesh.material);
    const swap = (old) => {
      if (old.name !== 'default' && old.name !== 'defaultDouble') return old;
      Object.assign(old.uniforms, shared, {
        rainRoof: { value: roof.texture },
        rainArea: { value: roof.area },
        rainSize: { value: roof.size },
      });
      if (copies.has(old)) return copies.get(old);
      const source = old.fragmentShader;
      const colorLine = 'vec3 col = modifyCol(vColor);';
      if (!source.includes(colorLine) || !source.includes('void main(){') || !source.includes('gl_FragColor')) {
        console.warn('[Rain] unknown ground shader, left unchanged');
        return old;
      }
      const head = /uniform\s+vec3\s+colorMultiplier/.test(source) ? '' : 'uniform vec3 colorMultiplier;';
      const fragmentShader = source
        .replace('void main(){', `${head}${WET_CODE}\nvoid rainInner(){`)
        .replace(colorLine, 'vec3 col = applyRain(modifyCol(vColor));') +
        '\nvoid main(){ rainInner(); gl_FragColor.rgb = mix(gl_FragColor.rgb, rainReflected, rainMix); }\n';
      const material = new Material({
        name: old.name,
        side: old.side,
        transparent: old.transparent,
        depthWrite: old.depthWrite,
        depthTest: old.depthTest,
        vertexColors: old.vertexColors,
        vertexShader: old.vertexShader,
        fragmentShader,
      });
      material.blending = old.blending;
      material.extensions = { derivatives: true };
      material.uniforms = old.uniforms;
      copies.set(old, material);
      return material;
    };
    const old = originals.get(mesh);
    mesh.material = Array.isArray(old) ? old.map(swap) : swap(old);
  }

  // ---- Passe de reflet : on dessine la scène vue par une caméra miroir ----
  let mirrorCam = null, mirrorMatrix = null, look = null, screenTex = null;

  function reflectionPass(render, scene, camera, h) {
    const gl = renderer.getContext();
    if (!mirrorCam) {
      mirrorCam = new camera.constructor();
      mirrorMatrix = shared.rainMatrix.value;
      look = new camera.position.constructor();
    }
    if (!screenTex) {
      screenTex = newTexture(gl, gl.LINEAR);
      renderer.state.bindTexture(gl.TEXTURE_2D, null);
      shared.rainTex.value = wrapTexture(screenTex);
    }

    const e = camera.matrixWorld.elements;
    mirrorCam.position.set(e[12], 2 * h - e[13], e[14]);
    mirrorCam.up.set(e[4], -e[5], e[6]);
    look.set(e[12] - e[8], 2 * h - e[13] + e[9], e[14] - e[10]);
    mirrorCam.lookAt(look);
    mirrorCam.projectionMatrix.copy(camera.projectionMatrix);
    mirrorCam.projectionMatrixInverse.copy(camera.projectionMatrixInverse);
    mirrorCam.updateMatrixWorld(true);

    mirrorMatrix.set(0.5, 0, 0, 0.5, 0, 0.5, 0, 0.5, 0, 0, 0.5, 0.5, 0, 0, 0, 1);
    mirrorMatrix.multiply(mirrorCam.projectionMatrix);
    mirrorMatrix.multiply(mirrorCam.matrixWorldInverse);

    // coupe tout ce qui est sous le sol (plan proche oblique)
    const w = mirrorCam.matrixWorldInverse.elements;
    let nx = w[4], ny = w[5], nz = w[6];
    let c = -(nx * (w[4] * h + w[12]) + ny * (w[5] * h + w[13]) + nz * (w[6] * h + w[14]));
    const p = mirrorCam.projectionMatrix.elements;
    const qx = (Math.sign(nx) + p[8]) / p[0];
    const qy = (Math.sign(ny) + p[9]) / p[5];
    const qw = (1 + p[10]) / p[14];
    const s = 2 / (nx * qx + ny * qy - nz + c * qw);
    nx *= s; ny *= s; nz *= s; c *= s;
    p[2] = nx;
    p[6] = ny;
    p[10] = nz + 1 - 0.003;
    p[14] = c;

    renderer.clear();
    render.call(renderer, scene, mirrorCam);
    renderer.state.activeTexture(gl.TEXTURE0);
    renderer.state.bindTexture(gl.TEXTURE_2D, screenTex);
    gl.copyTexImage2D(gl.TEXTURE_2D, 0, gl.RGB, 0, 0, gl.drawingBufferWidth, gl.drawingBufferHeight, 0);
    renderer.state.bindTexture(gl.TEXTURE_2D, null);
    renderer.clear();
  }

  let nextLevel = 0, busy = false;
  function hookRender() {
    if (!renderer || hooked === renderer) return;
    hooked = renderer;
    screenTex = null;
    const render = renderer.render;
    renderer.render = function (scene, camera) {
      shared.rainMirror.value = 0;
      if (!busy && show && saved.mirror && saved.wet > 0 && camera && camera.isPerspectiveCamera &&
          renderer.getRenderTarget() === null) {
        const entry = [...live].find((l) => {
          let o = l.map;
          while (o.parent) o = o.parent;
          return o === scene;
        });
        if (entry) {
          busy = true;
          try {
            camera.updateMatrixWorld();
            const e = camera.matrixWorld.elements;
            const now = performance.now();
            if (now >= nextLevel) {
              nextLevel = now + 250;
              entry.level = groundLevel(entry.grid, e[12], e[13], e[14]);
            }
            if (entry.level !== null && e[13] > entry.level + 0.1) {
              entry.drops.visible = false;
              shared.rainPlane.value = entry.level;
              reflectionPass(render, scene, camera, entry.level);
              shared.rainMirror.value = saved.strength / 100;
            }
          } catch (err) {
            console.warn('[Rain] reflection failed', err);
          } finally {
            entry.drops.visible = show && saved.rain;
            busy = false;
          }
        }
      }
      return render.apply(this, arguments);
    };
  }

  function addRainToMap(map, meshes) {
    const tri = readTriangles(meshes);
    if (!tri.faces) return;
    const grid = makeRoofGrid(tri);

    const sample = meshes[0];
    const materials = [].concat(...meshes.map((m) => originals.get(m) || m.material));
    const gameMaterial = materials.find((m) => m.name === 'defaultDouble') || materials.find((m) => m.name === 'default') || materials[0];
    const Geometry = baseClass(sample.geometry, 'isBufferGeometry');
    const Attribute = baseClass(sample.geometry.attributes.position, 'isBufferAttribute');
    const Material = baseClass(gameMaterial, 'isShaderMaterial');
    const Mesh = baseClass(sample, 'isMesh');

    const BOX = 36, homes = new Float32Array(MAX_DROPS * 2);
    const corner = new Float32Array(MAX_DROPS * 8), seed = new Float32Array(MAX_DROPS * 8);
    const column = new Float32Array(MAX_DROPS * 12).fill(1e9), index = new Uint32Array(MAX_DROPS * 6);
    const corners = [[-1, 0], [1, 0], [1, 1], [-1, 1]];
    for (let i = 0; i < MAX_DROPS; i++) {
      homes[i * 2] = Math.random() * BOX;
      homes[i * 2 + 1] = Math.random() * BOX;
      const s = [Math.random(), 12 + Math.random() * 6];
      corners.forEach((c, k) => {
        corner.set(c, i * 8 + k * 2);
        seed.set(s, i * 8 + k * 2);
      });
      index.set([0, 1, 2, 0, 2, 3].map((k) => i * 4 + k), i * 6);
    }

    const geometry = new Geometry();
    const columns = new Attribute(column, 3);
    geometry.setAttribute('position', new Attribute(new Float32Array(MAX_DROPS * 12), 3));
    geometry.setAttribute('corner', new Attribute(corner, 2));
    geometry.setAttribute('seed', new Attribute(seed, 2));
    geometry.setAttribute('column', columns);
    geometry.setIndex(new Attribute(index, 1));

    const material = new Material({
      uniforms: { rainTime: shared.rainTime },
      vertexShader: RAIN_VERTEX,
      fragmentShader: RAIN_FRAGMENT,
      transparent: true,
      depthWrite: false,
      side: 2,
    });

    const drops = new Mesh(geometry, material);
    drops.name = 'particle rain_only';
    drops.frustumCulled = false;
    drops.renderOrder = 10;
    drops.visible = show && saved.rain;
    drops.raycast = () => {};

    let next = 0;
    drops.onBeforeRender = (r, s, camera) => {
      const now = performance.now();
      if (now < next) return;
      next = now + 100;
      const m = camera.matrixWorld.elements;
      const used = Math.round((MAX_DROPS * saved.drops) / 100);
      geometry.setDrawRange(0, used * 6);
      for (let i = 0; i < used; i++) {
        const x = homes[i * 2] + Math.round((m[12] - homes[i * 2]) / BOX) * BOX;
        const z = homes[i * 2 + 1] + Math.round((m[14] - homes[i * 2 + 1]) / BOX) * BOX;
        const gi = Math.floor((x - grid.left) / grid.cell);
        const gj = Math.floor((z - grid.back) / grid.cell);
        const inside = gi >= 0 && gj >= 0 && gi < grid.W && gj < grid.H;
        const floor = inside ? grid.top[gj * grid.W + gi] : -1e9;
        for (let k = 0; k < 4; k++) column.set([x, z, floor], i * 12 + k * 3);
      }
      columns.needsUpdate = true;
    };

    if (!shared.rainMatrix.value) shared.rainMatrix.value = new map.matrixWorld.constructor();
    map.add(drops);
    const roof = makeRoofTexture(grid);
    for (const mesh of meshes) coverWithRain(mesh, Material, roof);
    live.add({ map, grid, roof, drops, level: null });
    LOG('rain ready');
  }

  function frame() {
    requestAnimationFrame(frame);
    shared.rainTime.value = (performance.now() / 1000) % 1000;
    for (const l of live) {
      if (!l.map.parent) {
        live.delete(l);
        if (l.roof) l.roof.free();
        nextLevel = 0;
      }
    }
  }
  requestAnimationFrame(frame);

  function scan() {
    hookRender();
    for (let i = scenes.length - 1; i >= 0; i--) {
      const scene = scenes[i].deref();
      if (!scene) { scenes.splice(i, 1); continue; }
      const maps = [];
      scene.traverse((o) => { if (/^map/i.test(o.name) && !done.has(o)) maps.push(o); });
      for (const map of maps) {
        const meshes = [];
        map.updateMatrixWorld(true);
        map.traverse((o) => { if (o.isMesh && o.geometry && o.geometry.attributes.position) meshes.push(o); });
        if (!meshes.length) continue;
        done.add(map);
        try { addRainToMap(map, meshes); }
        catch (e) { console.warn('[Rain] could not add rain to the map', e); }
      }
    }
  }

  function refresh() {
    shared.rainWet.value = show ? saved.wet / 100 : 0;
    for (const l of live) l.drops.visible = show && saved.rain;
    drawPanel();
  }

  // ---- Menu (F2) ----
  let panel = null, open = false;
  const controls = new Map();

  function setOpen(on) {
    open = on;
    if (on && document.pointerLockElement) document.exitPointerLock();
    drawPanel();
  }

  function make(tag, css, text) {
    const el = document.createElement(tag);
    el.style.cssText = css;
    if (text !== undefined) el.textContent = text;
    return el;
  }

  function buildPanel() {
    panel = make('div', 'position:fixed;left:50%;top:50%;transform:translate(-50%,-50%);z-index:100000;' +
      'width:min(360px,90vw);padding:20px;background:rgba(20,28,38,.92);color:#fff;border-radius:10px;' +
      'border:1px solid rgba(255,255,255,.2);font-family:sans-serif;user-select:none');
    for (const type of ['mousedown', 'mouseup', 'click', 'pointerdown', 'pointerup', 'touchstart', 'touchend', 'wheel', 'keyup', 'contextmenu']) {
      panel.addEventListener(type, (e) => e.stopPropagation());
    }
    panel.append(make('h2', 'margin:0 0 16px;text-align:center;font-size:20px', 'Réglages Pluie'));

    const addRow = (key, label, min) => {
      const row = make('label', 'display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;font-size:14px');
      row.append(make('span', 'flex:1', label));
      const input = make('input', '');
      let value = null;
      if (min === undefined) {
        input.type = 'checkbox';
        input.onchange = () => { saved[key] = input.checked; save(); refresh(); };
        row.append(input);
      } else {
        Object.assign(input, { type: 'range', min, max: 100, step: 5 });
        input.style.cssText = 'width:120px;margin:0 8px';
        value = make('span', 'width:40px;text-align:right');
        input.oninput = () => { saved[key] = Number(input.value); save(); refresh(); };
        row.append(input, value);
      }
      controls.set(key, { input, value });
      panel.append(row);
    };
    addRow('rain', 'Pluie qui tombe (F8)');
    addRow('drops', 'Quantité de gouttes', 5);
    addRow('wet', 'Sol mouillé', 0);
    addRow('mirror', 'Reflets au sol');
    addRow('strength', 'Force des reflets', 0);

    const close = make('button', 'display:block;width:100%;margin-top:16px;padding:8px;background:#3b82f6;color:#fff;border:none;border-radius:6px;cursor:pointer', 'Fermer');
    close.onclick = () => setOpen(false);
    panel.append(close);
    document.body.append(panel);
  }

  function drawPanel() {
    if (!document.body || (!panel && !open)) return;
    if (!panel) buildPanel();
    panel.style.display = open ? 'block' : 'none';
    for (const [key, { input, value }] of controls) {
      if (input.type === 'checkbox') input.checked = saved[key];
      else input.value = saved[key];
      if (value) value.textContent = saved[key] + '%';
    }
  }

  setInterval(scan, 1000);
  refresh();

  window.addEventListener('keydown', (e) => {
    if (e.repeat || e.altKey || e.ctrlKey) return;
    if (e.code === 'Escape' && open) { e.stopImmediatePropagation(); setOpen(false); return; }
    if (e.code === MENU_KEY) setOpen(!open);
    else if (e.code === TOGGLE_KEY) show = !show;
    else if (e.code === RAIN_KEY) saved.rain = !saved.rain;
    else return;
    save();
    refresh();
    e.preventDefault();
  }, true);
})();
