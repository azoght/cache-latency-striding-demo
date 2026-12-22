# Cache Latency Striding Demo

An interactive 3D visualization of how cache latency changes with access stride, block size, number of sets, and associativity.

<img width="1140" height="854" alt="image" src="https://github.com/user-attachments/assets/906bb9c5-77c4-4647-9c93-34f16f0c06f2" />

Sweep the parameters and watch the latency surface move: small strides stay inside a cache line and hit, strides that match the set spacing collide in the same set and thrash, and larger block sizes shift where the cliffs land. It is a hands-on way to build intuition for why memory access patterns dominate performance in systems code.

## Run it

Open `index.html` in a browser, or use the live demo linked in the About section. No build step.

## Background

Built to explore cache behaviour from UBC computer systems coursework (CPSC 313). The interactive page is `stridedaccesscachelatencyinteractive.html`.

## License

MIT
