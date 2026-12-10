<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Lilies Across the Rift</title>
<style>
  html, body { margin: 0; height: 100%; background: #090516; color: #fff1fb; }
  body { overflow: hidden; font: 700 1rem system-ui, sans-serif; }
  .backdrop { position: fixed; inset: 0; overflow: hidden; pointer-events: none;
    background: radial-gradient(ellipse at center, #311766, transparent 64%),
      linear-gradient(123deg, #130a28 21%, #50114e 21.2%, #180a2f 49%, #09172e 82%); }
  .backdrop::before, .backdrop::after { content: ''; position: absolute; inset: 0; }
  .backdrop::before { background: radial-gradient(circle, #ec69f8 20%, transparent 27%) 0 0 / 7px 7px;
    opacity: .23; mask-image: linear-gradient(132deg, #000, transparent 42%, transparent 63%, #000); }
  .backdrop::after { background: repeating-conic-gradient(from 14deg at 52% 48%,
      transparent 0deg 12deg, #ad6eff55 12.1deg 12.4deg, transparent 12.5deg 19deg);
    mask-image: radial-gradient(ellipse, transparent 33%, #000 93%); }
  .rift { position: absolute; top: 50%; left: 50%; width: min(72vw, 62vh); aspect-ratio: 1;
    transform: translate(-50%, -50%) rotate(-13deg) scaleX(.88);
    border: 2px solid #b98cff90; border-radius: 46% 52% 43% 56%;
    box-shadow: -8px 4px #f326a36b, 8px -4px #37d7ed65, 0 0 75px #8044fb56; }
  canvas { position: fixed; inset: 0; display: block; width: 100%; height: 100%; }
  #rift-effects, #spider-web { pointer-events: none; }
  #flowers.spider-active { cursor: none; }
  h1 { position: fixed; top: clamp(1rem, 4vw, 3rem); left: clamp(1rem, 5vw, 4rem);
    margin: 0; font: italic 900 clamp(1.35rem, 4vw, 3.7rem)/.93 system-ui, sans-serif;
    letter-spacing: -.07em; text-transform: uppercase; text-shadow: 3px 3px #a919bd, -2px -1px #006d91;
    pointer-events: none; }
  .controls { position: fixed; right: 1rem; bottom: 1rem; display: flex; gap: .65rem; }
  button { padding: .55rem .8rem; background: #140c28; color: inherit;
    font: inherit; border: 1px solid #ba86ef; box-shadow: 3px 3px #a6239d; cursor: pointer; }
  button:focus-visible, a:focus-visible { outline: 2px solid #6ff4ff; outline-offset: 3px; }
  #music-status { position: fixed; right: 1rem; bottom: 4.25rem; color: #adf5ff; }
  p { position: fixed; inset: 40% 1rem auto; text-align: center; }
</style>
<div class="backdrop" aria-hidden="true"><div class="rift"></div></div>
<canvas id="rift-effects" aria-hidden="true"></canvas>
<canvas id="flowers" aria-label="Animated point-cloud bouquet of violet-blue lilies"></canvas>
<canvas id="spider-web" aria-hidden="true"></canvas>
<h1>Lilies Across<br>the Rift</h1>
<div class="controls">
  <button type="button" id="motion">Pause motion</button>
  <button type="button" id="music">Play music</button>
</div>
<audio id="soundtrack" src="am-i-dreaming.mp3" preload="none" loop></audio>
<output id="music-status" role="status"></output>
<p hidden role="status"></p>
<script>
  const canvas = document.querySelector('#flowers');
  const effects = document.querySelector('#rift-effects');
  const ink = effects.getContext('2d');
  const web = document.querySelector('#spider-web');
  const silk = web.getContext('2d');
  const spider = { x: 0, y: 0, visible: false };
  const button = document.querySelector('#motion');
  const music = document.querySelector('#music');
  const soundtrack = document.querySelector('#soundtrack');
  const musicStatus = document.querySelector('#music-status');
  soundtrack.addEventListener('playing', () => { music.textContent = 'Pause music'; });
  soundtrack.addEventListener('pause', () => { music.textContent = 'Play music'; });
  music.addEventListener('click', async () => {
    if (!soundtrack.paused) {
      soundtrack.pause();
      return;
    }
    musicStatus.textContent = '';
    try {
      await soundtrack.play();
    } catch (error) {
      if (error.name !== 'AbortError') musicStatus.textContent = 'Unable to play the soundtrack.';
    }
  });
  const status = document.querySelector('p');
  const gl = canvas.getContext('webgl', { alpha: true });
  const points = [], hairs = [], threads = [], samples = [];
  const tau = Math.PI * 2;
  let seed = 20261110;
  const random = () => (seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0) / 4294967296;
  const range = (a, b) => a + (b - a) * random();
  const mix = (a, b, t) => a.map((x, i) => x + (b[i] - x) * t);
  const normalize = v => v.map(x => x / (Math.hypot(...v) || 1));
  const cross = (a, b) => [a[1]*b[2]-a[2]*b[1], a[2]*b[0]-a[0]*b[2], a[0]*b[1]-a[1]*b[0]];
  const dot = (a, b) => a.reduce((sum, x, i) => sum + x * b[i], 0);
  const light = normalize([-.4, .6, .8]);
  const violetBlue = [.36, .32, .98], lavender = [.83, .84, 1], indigo = [.19, .065, .55];
  const pale = [1, .84, .9];
  const green = [.22, .43, .13], yellow = [.96, .8, .27];

  // The nodes drift across the scene and connect to the pointer only within reach.
  function drawSpider(width, height, dpr, time) {
    if (!silk) return;
    if (web.width !== width || web.height !== height) {
      web.width = width;
      web.height = height;
    }
    const w = width/dpr, h = height/dpr;
    silk.setTransform(dpr, 0, 0, dpr, 0, 0);
    silk.clearRect(0, 0, w, h);
    if (!spider.visible) return;

    const reach = Math.min(195, Math.min(w,h)*.3);
    const count = Math.max(70, Math.min(290, Math.round(w*h/5200)));
    silk.lineWidth = .8;
    for (let i = 1; i <= count; i++) {
      const x = (i*.618034%1)*w + 22*Math.sin(time*.8 + i);
      const y = (i*.754878%1)*h + 18*Math.cos(time*.7 + i*1.7);
      const strength = 1 - Math.hypot(x-spider.x,y-spider.y)/reach;
      if (strength <= 0) continue;
      silk.globalAlpha = strength*.72;
      silk.strokeStyle = i%3 === 0 ? '#fb64bd' : '#8beaff';
      silk.beginPath();
      silk.moveTo(spider.x, spider.y);
      silk.lineTo(x, y);
      silk.stroke();
      silk.fillStyle = '#d8faff';
      silk.fillRect(x-1,y-1,2,2);
    }

    silk.save();
    silk.globalAlpha = 1;
    silk.translate(spider.x,spider.y);
    silk.lineCap = 'round';
    silk.lineJoin = 'round';
    silk.beginPath();
    for (const side of [-1,1]) {
      for (let leg = 0; leg < 4; leg++) {
        const y = leg*3.3 - 5;
        const stride = Math.sin(time*13 + leg*Math.PI + side)*1.6;
        silk.moveTo(side*3,y);
        silk.lineTo(side*(10 + (leg%2)*2), y*1.7 - 2);
        silk.lineTo(side*(16 - Math.abs(leg-1.5)), y*2.5 + 3 + stride);
      }
    }
    silk.strokeStyle = '#130818';
    silk.lineWidth = 3.6;
    silk.stroke();
    silk.strokeStyle = '#ff72c0';
    silk.lineWidth = 1.4;
    silk.stroke();
    silk.beginPath();
    silk.ellipse(0, 4, 5.5, 7.5, 0, 0, tau);
    silk.moveTo(4, -4);
    silk.ellipse(0, -4, 4, 3.8, 0, 0, tau);
    silk.fillStyle = '#1a092a';
    silk.fill();
    silk.strokeStyle = '#8beaff';
    silk.stroke();
    silk.fillStyle = '#ff489f';
    silk.fillRect(-1, 1, 2, 6);
    silk.restore();
  }

  function drawRift(width, height, dpr, time, x, y) {
    if (!ink) return;
    if (effects.width !== width || effects.height !== height) {
      effects.width = width;
      effects.height = height;
    }
    const w = width/dpr, h = height/dpr, radius = Math.min(w,h)*.37;
    ink.setTransform(dpr, 0, 0, dpr, 0, 0);
    ink.clearRect(0, 0, w, h);
    ink.save();
    ink.translate(w*.5 - x*18, h*.48 - y*14);
    const colors = ['#53eaff', '#ff419f', '#c892ff'];
    const drift = time*.48;

    // Broken contour lines orbit outside the petals like offset comic inks.
    for (let i = 0; i < 9; i++) {
      const angle = i*tau/9 + drift*(i%2 ? -.8 : 1);
      const pulse = Math.sin(time*2.4 + i*1.7);
      const r = radius*(.78 + (i%3)*.14) + pulse*5;
      ink.strokeStyle = colors[i%3];
      ink.globalAlpha = .2 + .17*(1 + pulse);
      ink.lineWidth = i%3 === 0 ? 2.6 : 1.1;
      ink.beginPath();
      ink.ellipse(i%2 ? -4 : 4, 0, r, r*1.3, -.24, angle, angle + .19 + (i%4)*.09);
      ink.stroke();
    }

    // Tapered speed strokes travel outward in staggered bursts.
    for (let i = 0; i < 32; i++) {
      const phase = (time*(.35 + i%4*.07) + i*.618034)%1;
      const a = i*2.399963 + .08*Math.sin(time+i);
      const r = radius*(.75 + phase*1.1);
      const length = (15 + i%6*9)*(.55 + phase);
      ink.save();
      ink.rotate(a);
      ink.fillStyle = colors[i%3];
      ink.globalAlpha = Math.sin(phase*Math.PI)*(.16 + i%5*.075);
      ink.beginPath();
      ink.moveTo(r, 0);
      ink.lineTo(r + length, 1 + i%3);
      ink.lineTo(r + length*.73, -1.2);
      ink.closePath();
      ink.fill();
      ink.restore();
    }

    // Small diamonds and cross-shaped glints drift through the outer ring.
    for (let i = 0; i < 48; i++) {
      const a = i*2.399963 + drift*(i%2 ? -.28 : .36);
      const wave = Math.sin(time*(1 + i%3*.4) + i*1.9);
      const r = radius*(.8 + (i%11)*.062) + 9*wave;
      const px = Math.cos(a)*r, py = Math.sin(a)*r*1.18;
      const size = (i%8 === 0 ? 6 : 2) + 1.3*wave;
      ink.globalAlpha = .22 + .48*(wave+1)/2;
      ink.fillStyle = colors[i%3];
      ink.beginPath();
      ink.moveTo(px, py-size);
      ink.lineTo(px+size*.48, py);
      ink.lineTo(px, py+size);
      ink.lineTo(px-size*.48, py);
      ink.closePath();
      ink.fill();
      if (i%8 === 0) ink.fillRect(px-size, py-.5, size*2, 1);
    }
    ink.restore();
  }

  function basis(origin, direction) {
    const z = normalize(direction), x = normalize(cross([0, 1, 0], z)), y = cross(z, x);
    return ([a, b, c]) => origin.map((value, i) => value + a*x[i] + b*y[i] + c*z[i]);
  }

  function vertex(buffer, position, color, phase = random()) {
    buffer.push(...position, ...color, phase);
  }

  function petal(place, angle, length, width, kind, count) {
    const twist = range(-.65, .65), bend = range(-.18, .18), phase = range(0, tau);
    const ca = Math.cos(angle), sa = Math.sin(angle);
    const offsets = [[-.52, .19], [.35, .23], [-.25, .37], [.58, .4], [.15, .49], [-.66, .46]];
    function surface(u, v) {
      const w = width * Math.pow(Math.max(0, Math.sin(Math.PI * u ** .78)), .8);
      const curl = kind === 'wilt' ? .62*u - .2*u*u : .86*u - 1.03*u**3;
      const side = w*v + bend*u*u;
      const radius = length * (.06 + 1.16*u - .30*u**4);
      const fold = w * (twist*v*u - .36*v*v + .24*v*v*Math.sin(23*u + phase + 2*v));
      return place([ca*radius - sa*side, sa*radius + ca*side, length*curl + fold]);
    }
    for (let i = 0; i < count; i++) {
      const u = random() ** .86, v = range(-1, 1), edge = Math.abs(v);
      const p = surface(u, v);
      const du = surface(Math.min(u + .002, 1), v).map((x, j) => x - p[j]);
      const dv = surface(u, v + .002).map((x, j) => x - p[j]);
      let n = normalize(cross(du, dv));
      const front = n[2] >= 0;
      if (!front) n = n.map(x => -x);
      let color = mix(front ? indigo : [.30, .24, .56], violetBlue, .25 + .75*edge);
      color = mix(color, lavender, Math.max(edge**8, .48*u**12));
      color = mix(color, yellow, (1-u)**5 * (1-edge)**2);
      if (kind === 'wilt') color = mix(yellow, pale, .25 + .65*edge**2);
      if (kind === 'leaf') color = mix(green, [.46, .66, .23], .27*u + .45*Math.exp(-100*v*v));
      if (kind === 'lily' && offsets.some(([a,b]) => ((v-a)*.19)**2 + (u-b)**2 < .00012)) color = indigo;
      const shade = (.38 + .73*Math.max(0, dot(n, light))) * range(.72, 1.25);
      vertex(points, p, color.map(x => Math.min(1, x*shade)));
      if (i % 30 === 0) samples.push(p);
    }
    for (let i = 0; i < count / 32; i++) {
      const u = range(.13, .98), side = random() < .5 ? -1 : 1, phase = random();
      const p = surface(u, side), q = surface(Math.min(1, u + range(-.025, .035)), side*range(1.12, 1.48));
      vertex(hairs, p, kind === 'leaf' ? green : kind === 'wilt' ? pale : lavender, phase);
      vertex(hairs, q, kind === 'leaf' ? [.09, .15, .06] : kind === 'wilt' ? [.36, .21, .28] : indigo, phase);
    }
  }

  function lily(origin, direction, size, wilt = false) {
    const place = basis(origin, direction), start = range(0, tau);
    for (let i = 0; i < 6; i++) {
      const length = size * range(.88, 1.08);
      petal(place, start + i*tau/6 + range(-.08, .08), length, length*(i%2 ? .24 : .18),
        wilt ? 'wilt' : 'lily', wilt ? 4600 : 10800);
    }
    if (wilt) return;
    for (let i = 0; i < 7; i++) {
      const a = start + i*tau/6, height = size * (i === 6 ? .75 : range(.52, .68));
      const stem = t => [.26*t*t*Math.cos(a), .26*t*t*Math.sin(a), height*t];
      for (let j = 0; j < 320; j++) {
        const t = random();
        vertex(points, place(stem(t).map(x => x + range(-.009,.009))), mix(green, yellow, .6 + .4*t));
      }
      for (let j = 0; j < 280; j++) {
        const s = range(-1,1), a2 = range(0,tau), r = .022*Math.sqrt(1-s*s);
        const [x,y,z] = stem(1);
        vertex(points, place([x+.068*s*Math.sin(a)+r*Math.cos(a2)*Math.cos(a),
          y-.068*s*Math.cos(a)+r*Math.cos(a2)*Math.sin(a), z+r*Math.sin(a2)]),
          mix([.45,.16,.05], [.94,.53,.14], random()));
      }
    }
  }

  function buildBouquet() {
    const root = [.10, -2.25, -.3];
    const flowers = [
      [[-.62,.85,-.08], [-.53,.24,.78], 1.07],
      [[.62,.18,.28], [.33,.05,.95], 1.18],
      [[-.53,-.69,.11], [-.36,-.4,.84], 1.04],
      [[.73,-.67,-.14], [.24,-.94,.16], .88, true]
    ];
    const bud = [.33,1.16,-.28];
    for (const end of [...flowers.map(([origin]) => origin), bud]) {
      for (let i = 0; i < 4400; i++) {
        const t = random(), a = range(0,tau);
        const p = mix(root,end,t);
        p[0] += .14*Math.sin(Math.PI*t) + .025*Math.cos(a);
        p[2] -= .24*Math.sin(Math.PI*t) + .025*Math.sin(a);
        vertex(points, p, mix([.045,.11,.025], green, range(.1,.85)));
      }
    }
    for (const [y, direction] of [[.66,1],[.19,-1],[-.56,1],[-1.24,-1],[-1.63,1]]) {
      petal(basis([.10,y,-.31],[.15,.91,.36]), direction*1.28, range(.72,1.03), .13, 'leaf', 4800);
    }
    const placeBud = basis(bud,[.31,.89,.32]);
    for (let i = 0; i < 6400; i++) {
      const t = random(), a = range(0,tau), rib = Math.cos(3*a);
      const r = .13*Math.sin(Math.PI*t**.75)**.76*(1+.11*rib);
      const p = placeBud([r*Math.cos(a),r*Math.sin(a),t*.69]);
      vertex(points, p, mix(green, [.85,.79,.29], (.2+.8*t)*range(.43,1)));
      if (i%30 === 0) samples.push(p);
    }
    flowers.forEach(flower => lily(...flower));
    const rows = new Map();
    for (const p of samples) {
      const row = Math.floor(p[1]/.025);
      if (!rows.has(row)) rows.set(row, []);
      rows.get(row).push(p);
    }
    for (let i = 0; i < 7200; i++) {
      const a = samples[Math.floor(random()*samples.length)];
      const row = rows.get(Math.floor(a[1]/.025));
      const b = row[Math.floor(random()*row.length)], distance = Math.abs(a[0]-b[0]);
      if (distance < .22 || distance > 1.55) continue;
      const z = Math.min(a[2],b[2])-range(.17,.45), g = range(.23,.63), phase = random();
      vertex(threads, [a[0],a[1],z], [g,g*.89,g*.92], phase);
      vertex(threads, [b[0],b[1],z], [g,g*.89,g*.92], phase);
    }
  }

  function start() {
    if (!gl) throw new Error('WebGL is unavailable.');
    const program = gl.createProgram();
    function attach(type, source) {
      const shader = gl.createShader(type);
      gl.shaderSource(shader, source);
      gl.compileShader(shader);
      if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(shader));
      gl.attachShader(program, shader);
      gl.deleteShader(shader);
    }
    attach(gl.VERTEX_SHADER, `
      attribute vec3 position, color;
      attribute float phase;
      uniform vec2 tilt, scale, offset;
      uniform vec3 tint;
      uniform float time, size, opacity, bias, inkShift;
      varying vec4 ink;
      void main() {
        vec3 p = position;
        p += .039 * sin(p.yzx * vec3(2.1,2.5,3.1) + time * vec3(.64,.49,.57));
        p += .004 * sin(phase * 71. + time * vec3(1.9,2.3,2.1));
        p.y += .21;
        float cy=cos(tilt.x), sy=sin(tilt.x), cx=cos(tilt.y), sx=sin(tilt.y);
        p = vec3(p.x*cy+p.z*sy, p.y, p.z*cy-p.x*sy);
        p = vec3(p.x, p.y*cx-p.z*sx, p.y*sx+p.z*cx);
        float w = 6. - p.z;
        gl_Position = vec4(p.xy*scale + offset*w, (-p.z*.15-bias)*w, w);
        gl_PointSize = size*6./w;
        ink = vec4(mix(color, tint * (.28 + .72 * max(color.r, max(color.g, color.b))), inkShift), opacity);
      }`);
    attach(gl.FRAGMENT_SHADER, `
      precision mediump float;
      varying vec4 ink;
      void main() { gl_FragColor = ink; }`);
    gl.linkProgram(program);
    if (!gl.getProgramParameter(program, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(program));
    gl.useProgram(program);
    const attributes = ['position','color','phase'].map(name => gl.getAttribLocation(program,name));
    const uniforms = Object.fromEntries(['tilt','scale','time','size','opacity','bias','offset','tint','inkShift']
      .map(name => [name,gl.getUniformLocation(program,name)]));
    buildBouquet();
    function upload(data) {
      const buffer = gl.createBuffer(), count = data.length / 7;
      gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
      gl.bufferData(gl.ARRAY_BUFFER, new Float32Array(data), gl.STATIC_DRAW);
      data.length = 0;
      return { buffer, count };
    }
    const dust = upload(points), edges = upload(hairs), lines = upload(threads);
    samples.length = 0;
    function draw(batch, mode, opacity, bias) {
      gl.uniform1f(uniforms.opacity, opacity);
      gl.uniform1f(uniforms.bias, bias);
      gl.bindBuffer(gl.ARRAY_BUFFER, batch.buffer);
      attributes.forEach((attribute,i) => {
        gl.enableVertexAttribArray(attribute);
        gl.vertexAttribPointer(attribute, i === 2 ? 1 : 3, gl.FLOAT, false, 28, i*12);
      });
      gl.drawArrays(mode, 0, batch.count);
    }
    const motion = matchMedia('(prefers-reduced-motion: reduce)');
    let paused = motion.matches, time = 0, last = performance.now(), queued = false;
    let x = 0, y = 0, targetX = 0, targetY = 0;
    function schedule() {
      if (queued) return;
      queued = true;
      requestAnimationFrame(render);
    }
    function render(now) {
      queued = false;
      if (!paused) {
        time += Math.min(.05, (now-last)/1000);
        x += .06*(targetX-x);
        y += .06*(targetY-y);
      }
      last = now;
      const dpr = Math.min(devicePixelRatio || 1, 2);
      const width = Math.max(1, Math.round(canvas.clientWidth*dpr));
      const height = Math.max(1, Math.round(canvas.clientHeight*dpr));
      if (canvas.width !== width || canvas.height !== height) {
        canvas.width = width;
        canvas.height = height;
      }
      drawRift(width, height, dpr, time, x, y);
      drawSpider(width, height, dpr, time);
      gl.viewport(0,0,width,height);
      const aspect = width/height, focal = Math.min(2.52, 3.15*aspect);
      gl.uniform2f(uniforms.scale, focal/aspect, focal);
      gl.uniform2f(uniforms.tilt, .1*Math.sin(time*.23)+.26*x, .04*Math.cos(time*.17)+.16*y);
      gl.uniform1f(uniforms.time, time);
      gl.uniform1f(uniforms.size, Math.max(1.15, Math.min(height,width*1.3)/420));
      gl.depthMask(true);
      gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT);
      gl.disable(gl.BLEND);
      const split = (4 + Math.sin(time*1.6))*dpr/width;
      gl.uniform1f(uniforms.inkShift, 1);
      gl.uniform2f(uniforms.offset, -split, 2*dpr/height);
      gl.uniform3f(uniforms.tint, .83, .06, .47);
      draw(dust, gl.POINTS, 1, -.012);
      gl.uniform2f(uniforms.offset, split, -2*dpr/height);
      gl.uniform3f(uniforms.tint, .04, .62, .83);
      draw(dust, gl.POINTS, 1, -.012);
      gl.clear(gl.DEPTH_BUFFER_BIT);
      gl.uniform2f(uniforms.offset, 0, 0);
      gl.uniform1f(uniforms.inkShift, 0);
      draw(dust, gl.POINTS, 1, 0);
      gl.enable(gl.BLEND);
      gl.depthMask(false);
      draw(lines, gl.LINES, .16, 0);
      draw(edges, gl.LINES, .54, .004);
      if (!paused) schedule();
    }
    function setPaused(value) {
      paused = value;
      if (paused) showSpider(false);
      button.textContent = paused ? 'Resume motion' : 'Pause motion';
      last = performance.now();
      schedule();
    }
    gl.enable(gl.DEPTH_TEST);
    gl.depthFunc(gl.LEQUAL);
    gl.blendFuncSeparate(gl.SRC_ALPHA,gl.ONE_MINUS_SRC_ALPHA,gl.ONE,gl.ONE_MINUS_SRC_ALPHA);
    addEventListener('resize', schedule);
    function showSpider(visible) {
      spider.visible = visible;
      canvas.classList.toggle('spider-active', visible);
    }
    canvas.addEventListener('pointerleave', () => {
      showSpider(false);
      schedule();
    });
    canvas.addEventListener('pointercancel', () => {
      showSpider(false);
      schedule();
    });
    addEventListener('pointermove', event => {
      if (paused || event.pointerType === 'touch') return;
      if (silk && event.target === canvas) {
        spider.x = event.clientX;
        spider.y = event.clientY;
        showSpider(true);
      }
      targetX = event.clientX/innerWidth*2-1;
      targetY = event.clientY/innerHeight*2-1;
    });
    document.documentElement.addEventListener('pointerleave', () => { targetX = targetY = 0; });
    button.addEventListener('click', () => setPaused(!paused));
    addEventListener('keydown', event => {
      if (event.code !== 'Space' || event.repeat || event.target.closest?.('button, a')) return;
      event.preventDefault();
      setPaused(!paused);
    });
    motion.addEventListener('change', event => setPaused(event.matches));
    setPaused(paused);
  }

  try {
    start();
  } catch (error) {
    console.error(error);
    button.hidden = true;
    status.textContent = 'This flower animation needs a browser with WebGL enabled.';
    status.hidden = false;
  }
</script>
</html>
