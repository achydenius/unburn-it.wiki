# TODO:
- [x] add initial audio loops & cross fading
- [x] initial movement: rotate horizontally by dragging mouse
- [x] play button interaction: hover and click with sound
- [x] underwater post processing effect
- [x] add the lyrics
- [x] add some kind of transition to lyrics (blur/fade + the existing distortion?)
- [ ] move the fish around
- [ ] move some of the objects up and down with water
- [ ] move from bottom of the main level back to intro (or beginning)
- [ ] add custom cursor
- [ ] add the main scene interaction objects
- [ ] transition from intro to main scene: a more controlled spin/rotation
- [ ] add small amount of shading to the scene
- [ ] custom loader instead of Babylon.js default
- [ ] start button or similar for requiring action from user and enabling sounds
- [ ] easing at the end of main part
- [x] some ambient sounds after song has played through

# Bugs
- [ ] mouse over triggers the sound before everything is loaded
- [ ] ambient sound order: V1 <--> V4 <--> V2 <--> V3
- [ ] fix lyrics positions to the scene (instead of triggering them when time's up)

# Additional TODO/ideas:
- [ ] add blur towards the edges of the sceen (depth of field effect)?
- [ ] add fish eye lens effect?
- [ ] add some bubbles or similar horizontally moving sprites?
- [ ] add glow/light effect down from the surface?
- [ ] easing for the camera up and movement boundaries or remove vertical movement altogether
- [ ] animate the displacement a bit? A custom perlin noise -shader?

# Infrastructure/technical TODO:
- [x] TypeScript
- [x] CDK for setting up infrastructure
- [x] deployment pipeline (CDK)
- [x] separate dev & prod deployments (dev.unburn.it & unburn.it)
- [x] optimize .glb size (mostly textures)
- [ ] favicon
- [ ] social sharing metadata etc. (also for placeholder page)
- [x] replace Howler with Babylon.js audio
- [ ] split JS code at least into loader (small) and main (the large one) bundles
- [ ] simple analytics (or is AWS enough?)
- [ ] support older browsers via Babel (especially Promises/async/await)
- ~[ ] redirect www.unburn.it to unburn.it (?)~
- ~[ ] remove wiping S3 production at some point (?)~
- [ ] PEP or similar(?): https://doc.babylonjs.com/start/chap1/first_app
- [ ] WebM instead of mp3 (?)
- [ ] verify that interaction works with mobile (esp. pinch, etc.)
- [ ] can B.js events/actions be used to clean up stuff?
- [ ] full screen on mobile
