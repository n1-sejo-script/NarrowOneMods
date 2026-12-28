[Dark Night - weather and atmosphere-11.0.0.txt](https://github.com/user-attachments/files/36902742/Dark.Night.-.weather.and.atmosphere-11.0.0.txt)
// ==UserScript==
// @name         Dark Night - weather and atmosphere
// @version      11.0.0
// @description  Black fog, night sky, rain and lightning. F6: lightning. F9: rain. Page Up / Page Down: vision radius.
// @author        N1|ֆ𝔢𝔧𝔬
// @match        https://narrow.one/*
// @match        https://*.narrow.one/*
// @exclude      https://classic.narrow.one/*
// @run-at       document-start
// @grant        none
// ==/UserScript==

(() => {
  'use strict';

  const SATURATION = 0.26;   // 0 = noir et blanc, 1 = couleurs normales
  const KEY = 'nuitSombre.distance';
  let distance = 7;
  try { distance = Number(localStorage.getItem(KEY)) || 7; } catch (e) {}

  // Le brouillard est ajouté directement dans les shaders WebGL du jeu,
  // donc il fonctionne même si Three.js n'est pas visible depuis la page.
  const programmes = new Map();   // programme -> emplacements des uniforms
  let patches = 0;

  // Ciel bleu nuit (rouge, vert, bleu de 0 à 1) : haut, milieu, horizon
  const CIEL = { skyHighCol: [0.07, 0.11, 0.28], skyMidCol: [0.11, 0.17, 0.40], skyLowCol: [0.14, 0.20, 0.44] };
  const couleursCiel = new WeakMap();   // emplacement d'uniform -> couleur imposée

  // Éclairs : aucun changement des shaders, seulement la luminosité de l'image
  const OBSCURITE = 0.55;          // luminosité entre deux éclairs (1 = normale)
  const ECART = [8000, 30000];     // ms entre deux éclairs (min, max)
  let eclairsActifs = true;
  try { eclairsActifs = localStorage.getItem('nuitSombre.lightning') !== 'off'; } catch (e) {}
  let eclat = 0, avantEclat = -1;  // intensité actuelle, 0 à 1
  let debutEclair = -1e9, coups = [], voile = null;
  let prochain = performance.now() + 5000;
  function tirerCoups() {          // différent à chaque éclair
    const force = () => 0.55 + Math.random() * 0.45;
    const liste = [[0, 90 + Math.random() * 150, force()]];
    if (Math.random() < 0.3) {
      const debut = liste[0][1] + 80 + Math.random() * 220;
      liste.push([debut, debut + 60 + Math.random() * 120, force() * 0.8]);
    }
    return liste;
  }
  function orage() {
    const now = performance.now();
    if (now >= prochain) {
      debutEclair = now;
      coups = tirerCoups();
      prochain = now + ECART[0] + Math.random() * (ECART[1] - ECART[0]);
    }
    const t = now - debutEclair;
    const coup = coups.find(([debut, fin]) => t >= debut && t < fin);
    eclat = eclairsActifs && coup ? coup[2] : 0;
    if (eclat !== avantEclat && document.body) {
      avantEclat = eclat;
      if (!voile) {
        voile = document.createElement('div');
        voile.style.cssText = 'position:fixed;inset:0;z-index:99990;pointer-events:none;opacity:0;' +
          'background:linear-gradient(rgba(215,230,255,.9),rgba(170,190,235,.35))';
        document.body.appendChild(voile);
      }
      voile.style.opacity = String(eclat * 0.35);
      document.documentElement.style.setProperty('--ns-lum', String(OBSCURITE + eclat * 1.3));
    }
    requestAnimationFrame(orage);
  }
  requestAnimationFrame(orage);
  const actifs = new WeakMap();     // contexte -> portée du brouillard du programme en cours
  const projection = [0, 0];        // inverse de la projection de la caméra
  const vues = new WeakMap();       // contexte -> viewport

  function patch(src) {
    const main = /\bvoid\s+main\s*\(\s*(void)?\s*\)/;
    if (!main.test(src)) return src;
    if (src.includes('vNsPluie')) return src;   // la pluie gère elle-même son fondu
    // Ne pas toucher aux passes techniques (ombres / profondeur)
    if (/gl_FragColor\s*=\s*pack(Depth|Distance)ToRGBA/.test(src)) return src;

    let sortie = 'gl_FragColor';
    if (!src.includes('gl_FragColor')) {
      const m = src.match(/\bout\s+(?:(?:lowp|mediump|highp)\s+)?vec4\s+(\w+)\s*;/);
      if (!m) return src;
      sortie = m[1];
    }

    const ciel = /skydome|sky(High|Mid|Low)Col/i.test(src);
    const facteur = ciel ? '1.0'
      : '1.0 - smoothstep(nsFar * 0.4, nsFar, nsDistance())';  // le ciel reste visible

    patches++;
    return src.replace(main, 'void nsMainJeu()') + `
uniform highp float nsFar;
uniform highp vec2 nsInv;
uniform highp vec4 nsVue;
highp float nsDistance() {
  highp vec2 ndc = (gl_FragCoord.xy - nsVue.xy) / max(nsVue.zw, vec2(1.0)) * 2.0 - 1.0;
  return length(vec3(ndc * nsInv, 1.0)) / gl_FragCoord.w;
}
void main() {
  nsMainJeu();
  ${sortie}.rgb *= ${facteur};
}
`;
  }

  function hook(proto) {
    if (!proto) return;
    const { shaderSource, useProgram, clearColor, viewport, uniformMatrix4fv } = proto;

    proto.viewport = function (x, y, w, h) {
      vues.set(this, [x, y, w, h]);
      return viewport.call(this, x, y, w, h);
    };

    // Repère la matrice de la caméra en perspective
    proto.uniformMatrix4fv = function (loc, transpose, m, ...reste) {
      if (m && m.length === 16 && m[11] === -1 && m[15] === 0 && m[0] > 0 && Math.abs(m[0] - m[5]) > 0.001) {
        projection[0] = 1 / m[0];
        projection[1] = 1 / m[5];
      }
      return uniformMatrix4fv.call(this, loc, transpose, m, ...reste);
    };

    proto.shaderSource = function (shader, source) {
      try {
        if (this.getShaderParameter(shader, this.SHADER_TYPE) === this.FRAGMENT_SHADER) {
          source = patch(source);
        }
      } catch (e) { console.warn('[nuit-sombre]', e); }
      return shaderSource.call(this, shader, source);
    };

    // Remplace les couleurs du ciel du jeu
    const { getUniformLocation, uniform3f, uniform3fv } = proto;
    proto.getUniformLocation = function (program, name) {
      const loc = getUniformLocation.call(this, program, name);
      if (loc && CIEL.hasOwnProperty(name)) couleursCiel.set(loc, CIEL[name]);
      return loc;
    };
    proto.uniform3f = function (loc, x, y, z) {
      const c = loc && couleursCiel.get(loc);
      return c ? uniform3f.call(this, loc, c[0], c[1], c[2]) : uniform3f.call(this, loc, x, y, z);
    };
    proto.uniform3fv = function (loc, v, ...reste) {
      const c = loc && couleursCiel.get(loc);
      return c ? uniform3f.call(this, loc, c[0], c[1], c[2]) : uniform3fv.call(this, loc, v, ...reste);
    };

    // Envoie la distance choisie aux shaders
    proto.useProgram = function (program) {
      useProgram.call(this, program);
      if (!program) { actifs.delete(this); return; }
      if (!programmes.has(program)) {
        programmes.set(program, ['nsFar', 'nsInv', 'nsVue'].map((n) => this.getUniformLocation(program, n)));
      }
      const [far, inv, vue] = programmes.get(program);
      actifs.set(this, far ? { far, portee: -1 } : null);
      if (far) this.uniform1f(far, distance);
      if (inv) this.uniform2f(inv, projection[0], projection[1]);
      if (vue) {
        const v = vues.get(this) || [0, 0, this.drawingBufferWidth, this.drawingBufferHeight];
        this.uniform4f(vue, v[0], v[1], v[2], v[3]);
      }
    };

    ['drawArrays', 'drawElements', 'drawRangeElements', 'drawArraysInstanced', 'drawElementsInstanced'].forEach((nom) => {
      const dessine = proto[nom];
      if (!dessine) return;
      proto[nom] = function (...args) {
        const u = actifs.get(this);
        if (u && u.portee !== eclat) this.uniform1f(u.far, distance * (1 + 3 * (u.portee = eclat)));
        return dessine.apply(this, args);
      };
    });

    // Fond noir (on laisse le blanc, utilisé par les ombres, et le transparent)
    proto.clearColor = function (r, g, b, a) {
      if (a > 0 && !(r === 1 && g === 1 && b === 1)) r = g = b = 0;
      return clearColor.call(this, r, g, b, a);
    };
  }

  hook(window.WebGLRenderingContext && WebGLRenderingContext.prototype);
  hook(window.WebGL2RenderingContext && WebGL2RenderingContext.prototype);

  // Désaturation + petit message à l'écran
  let message, minuteur;
  function afficher(texte) {
    if (!document.body) return;
    if (!message) {
      message = document.createElement('div');
      message.style.cssText = 'position:fixed;left:50%;top:70px;transform:translateX(-50%);z-index:99999;' +
        'pointer-events:none;padding:8px 14px;border-radius:8px;background:rgba(0,0,0,.8);color:#fff;font:600 14px system-ui,sans-serif';
      document.body.appendChild(message);
    }
    message.style.whiteSpace = 'pre';
    message.textContent = texte;
    message.style.display = 'block';
    clearTimeout(minuteur);
    minuteur = setTimeout(() => { message.style.display = 'none'; }, 4000);
  }

  function demarrer() {
    const style = document.createElement('style');
    style.textContent = `canvas { filter: saturate(${SATURATION}) contrast(1.15) brightness(var(--ns-lum, ${OBSCURITE})) !important; }`;
    document.head.appendChild(style);
    setTimeout(() => afficher(patches
      ? `Dark Night on: ${distance} m\nF6: lightning   F9: rain`
      : 'Dark Night: no shader changed, reload the page'), 5000);
  }

  window.addEventListener('keydown', (e) => {
    if (e.code !== 'PageUp' && e.code !== 'PageDown') return;
    e.preventDefault();
    distance = Math.min(100, Math.max(3, distance + (e.code === 'PageUp' ? 1 : -1)));
    try { localStorage.setItem(KEY, distance); } catch (err) {}
    afficher(`Vision radius: ${distance} m`);
  }, true);

  // Récupère l'objet principal du jeu (même méthode que « the coolest mod ever »)
  let candidat = null;
  const bindOriginal = Function.prototype.bind;
  Function.prototype.bind = new Proxy(bindOriginal, {
    apply(cible, ctx, args) {
      const o = args[0];
      try { if (o && typeof o === 'object' && o.input != null) candidat = o; } catch (e) {}
      return Reflect.apply(cible, ctx, args);
    },
  });

  window.addEventListener('keydown', (e) => {
    if (e.code !== 'F6' || e.repeat) return;
    e.preventDefault();
    eclairsActifs = !eclairsActifs;
    try { localStorage.setItem('nuitSombre.lightning', eclairsActifs ? 'on' : 'off'); } catch (err) {}
    if (eclairsActifs) prochain = performance.now();
    afficher(`Lightning: ${eclairsActifs ? 'ON' : 'OFF'}`);
  }, true);

  /* ---------------- Pluie 3D : de vraies lignes placées dans le monde du jeu ---------------- */
  const GOUTTES = 4000;        // nombre de gouttes (baisse si ça rame)
  const ZONE = 32;             // largeur (m) du volume de pluie autour de la caméra
  const HAUTEUR = 16;          // hauteur (m) de ce volume
  const LONGUEUR = 0.55;       // longueur (m) d'une goutte
  const VITESSE = 14;          // vitesse de chute (m/s)
  const VENT = 0.125;          // inclinaison due au vent (garder 0.125 : sinon les gouttes sautent)
  const OPACITE = 0.6;

  let pluieActive = true;
  try { pluieActive = localStorage.getItem('nuitSombre.rain') !== 'off'; } catch (e) {}
  let pluie = null;

  const PLUIE_VS = `
    uniform float uChute;
    attribute vec3 aCoin;            // x : côté (-1/1), y : bas/haut (0/1), z : vitesse de la goutte
    varying float vNsPluie;
    void main() {
      float chute = uChute * aCoin.z;
      vec3 p = position;
      p.x += chute * ${VENT.toFixed(3)};
      p.y -= chute;
      // le volume suit la caméra, mais les gouttes restent fixes dans le monde
      vec3 taille = vec3(${ZONE.toFixed(1)}, ${HAUTEUR.toFixed(1)}, ${ZONE.toFixed(1)});
      p = cameraPosition + mod(p - cameraPosition, taille) - 0.5 * taille;
      vec3 axe = normalize(vec3(-${VENT.toFixed(3)}, 1.0, 0.0));
      p += axe * (aCoin.y * ${LONGUEUR.toFixed(2)});
      vec3 versCam = cameraPosition - p;
      float d = length(versCam);
      vec3 cote = normalize(cross(axe, versCam) + vec3(0.00001, 0.0, 0.0));
      p += cote * aCoin.x * max(0.006, d * 0.0011);
      // fondu : ni énorme contre l'oeil, ni visible trop loin
      vNsPluie = smoothstep(0.6, 2.0, d) * (1.0 - smoothstep(9.0, 16.0, d)) * (1.0 - 0.6 * aCoin.y);
      gl_Position = projectionMatrix * viewMatrix * vec4(p, 1.0);
    }`;
  const PLUIE_FS = `
    varying float vNsPluie;
    void main() {
      gl_FragColor = vec4(0.78, 0.85, 1.0, vNsPluie * ${OPACITE.toFixed(2)});
    }`;

  // Construit la pluie avec les classes 3D du jeu lui-même
  function creerPluie(g) {
    const mats = g.materials;
    const mat0 = mats && (mats.basicUnlitMat || mats.arrowTrailMat);
    let modele = null;
    g.scene.traverse((o) => {
      const a = o.isMesh && !o.isSkinnedMesh && !o.isInstancedMesh && o.geometry && o.geometry.attributes.position;
      if (!modele && a && !a.isInterleavedBufferAttribute && a.array instanceof Float32Array) modele = o;
    });
    if (!mat0 || !modele) return null;

    const pos = new Float32Array(GOUTTES * 12), coin = new Float32Array(GOUTTES * 12), index = [];
    const coins = [[-1, 0], [1, 0], [1, 1], [-1, 1]];
    for (let i = 0; i < GOUTTES; i++) {
      const x = Math.random() * ZONE, y = Math.random() * HAUTEUR, z = Math.random() * ZONE;
      const v = [1, 1.25, 1.5][i % 3];
      coins.forEach(([cx, cy], k) => {
        pos.set([x, y, z], i * 12 + k * 3);
        coin.set([cx, cy, v], i * 12 + k * 3);
      });
      const b = i * 4;
      index.push(b, b + 1, b + 2, b, b + 2, b + 3);
    }

    const Geometrie = modele.geometry.constructor;
    const Attribut = modele.geometry.attributes.position.constructor;
    const geo = new Geometrie();
    Object.keys(geo.attributes).forEach((n) => geo.deleteAttribute(n));
    geo.setAttribute('position', new Attribut(pos, 3));
    geo.setAttribute('aCoin', new Attribut(coin, 3));
    geo.setIndex(index);

    const uniforms = { uChute: { value: 0 } };
    const mat = new mat0.constructor({
      uniforms, vertexShader: PLUIE_VS, fragmentShader: PLUIE_FS,
      transparent: true, depthWrite: false, side: 2,
    });
    const mesh = new modele.constructor(geo, mat);
    mesh.name = 'particle rain';   // « particle » : ignorée par les ombres de « the coolest mod ever »
    mesh.frustumCulled = false;
    mesh.renderOrder = 10;
    mesh.onBeforeRender = () => {
      // 1024 = boucle sans saut pour les trois vitesses
      uniforms.uChute.value = (performance.now() / 1000 * VITESSE) % 1024;
    };
    return mesh;
  }

  // Ajoute la pluie à la scène, et la remet si le jeu change de scène
  setInterval(() => {
    const g = candidat;
    if (!g || !g.scene) return;
    try {
      if (!pluie) pluie = creerPluie(g);
      if (!pluie) return;
      if (pluie.parent !== g.scene) g.scene.add(pluie);
      pluie.visible = pluieActive;
    } catch (e) { console.warn('[nuit-sombre] pluie', e); }
  }, 1000);

  window.addEventListener('keydown', (e) => {
    if (e.code !== 'F9' || e.repeat) return;
    e.preventDefault();
    pluieActive = !pluieActive;
    if (pluie) pluie.visible = pluieActive;
    try { localStorage.setItem('nuitSombre.rain', pluieActive ? 'on' : 'off'); } catch (err) {}
    afficher(`Rain: ${pluieActive ? 'ON' : 'OFF'}`);
  }, true);

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', demarrer, { once: true });
  } else {
    demarrer();
  }
})();
