# Integració web

Revisat el 2026-12-31 amb Astro 7 i three.js 0.188. El patró s'ha provat amb una
escena real en Chromium; no s'ha mesurat la fluïdesa en mòbils físics.

## Requisits

- Text, enllaços, preus i dades sempre a l'HTML, mai només dins l'escena.
- Imatge fixa al lloc de l'escena, amb text alternatiu i mides reservades.
  Fes-la amb una captura de la mateixa escena.
- El codi 3D es descarrega quan l'escena s'acosta a la pantalla. Si és el primer
  que es veu, pinta abans la imatge.
- Amb `prefers-reduced-motion`, sense WebGL o si es perd el context, es queda la imatge.
- Fora de pantalla no es dibuixa. En desmuntar, allibera geometries, materials,
  textures i renderer.
- Els controls no bloquegen el desplaçament de la pàgina i les accions essencials
  tenen una alternativa amb teclat fora del canvas.

## Eleccions tècniques

- Fixa la versió exacta de `three` i `@types/three`: canvia sovint.
- `WebGLRenderer` per defecte. El
  [manual de three.js](https://threejs.org/manual/pages/webgpurenderer) descriu
  `WebGPURenderer` com a experimental; usa'l si l'escena en treu un benefici real
  i comprova'n la reserva a WebGL 2.
- three.js directe. Si l'escena comparteix estat amb una interfície React existent,
  React Three Fiber és una opció, no un requisit.
- Models externs en GLB, optimitzats amb `gltf-transform optimize entrada.glb sortida.glb`.
  Comprimeix en Meshopt per defecte: registra `MeshoptDecoder` a `GLTFLoader`.
- Per reduir cost: instàncies, menys draw calls, textures més petites o precalculades,
  nivells de detall i `devicePixelRatio` limitat a 2.

## Pressupost inicial

Punts de partida per ajustar amb proves, no regles de three.js: 3 MB de models i
textures, i Lighthouse mòbil de 85 en rendiment. Three.js afegeix més de 100 KB
comprimits de codi; carrega'l només on hi hagi 3D.

## Patró Astro

```astro
---
interface Props { poster: string; alt: string; width: number; height: number }
const { poster, alt, width, height } = Astro.props;
---
<div class="scene3d" data-scene3d style={`aspect-ratio:${width}/${height}`}>
  <img src={poster} alt={alt} width={width} height={height} />
</div>

<style>
  .scene3d { position: relative; }
  .scene3d img, .scene3d :global(canvas) { position: absolute; inset: 0; width: 100%; height: 100%; }
  .scene3d img { object-fit: cover; }
  .scene3d :global(canvas) { opacity: 0; transition: opacity .4s; touch-action: pan-y; }
  .scene3d[data-ready] :global(canvas) { opacity: 1; }
  .scene3d[data-ready] img { opacity: 0; }
</style>

<script>
  const still = matchMedia('(prefers-reduced-motion: reduce)');
  const io = new IntersectionObserver((entries) => {
    for (const { isIntersecting, target } of entries) {
      if (!isIntersecting) continue;
      io.unobserve(target);
      import('../three/scene')
        .then(({ mount }) => mount(target as HTMLElement))
        .catch((error) => console.warn('3D no disponible, es manté la imatge', error));
    }
  }, { rootMargin: '200px' });
  if (!still.matches) document.querySelectorAll('[data-scene3d]').forEach((el) => io.observe(el));
</script>
```

`mount(host)` crea el renderer i l'escena, afegeix el canvas amb `aria-hidden`,
marca `data-ready` després del primer fotograma i retorna `dispose`. A dins:

```ts
// Fora de pantalla no es dibuixa res.
const io = new IntersectionObserver(([e]) => renderer.setAnimationLoop(e.isIntersecting ? frame : null));
// Si la GPU perd el context, dispose treu el canvas i data-ready, i torna la imatge.
canvas.addEventListener('webglcontextlost', dispose, { once: true });
```

Amb transicions de pàgina de client, crida `dispose` abans del canvi i torna a
muntar l'escena després.

## Proves

Amb Playwright, comprova que:

1. El codi 3D no es demana fins que l'escena s'acosta.
2. L'escena surt en mòbil i ordinador, sense errors a la consola. Obre les captures.
3. Amb moviment reduït no es descarrega el codi i es veu la imatge.
4. Sense WebGL es veu la imatge.
5. Fora de pantalla no avança `renderer.info.render.frame`.
6. `WEBGL_lose_context.loseContext()` fa tornar la imatge.

Mesura la fluïdesa en un mòbil real de gamma mitjana abans de publicar. Si no
n'hi ha cap a l'abast, deixa-ho com a pendent.
