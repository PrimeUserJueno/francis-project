# The Francis Project: Henri, and a first product

My name is Jueno Morgan-Tate. I am building Henri, a proto-synthetic intelligence, as a step toward Francis. Francis is the actual synthetic intelligence, and the goal of the Francis Project.

I use the phrase synthetic intelligence on purpose. As I use the words, artificial intelligence mimics the appearance of a mind; synthetic intelligence is meant to do the work of a mind in its own right. I keep this definition pinned on X:

> A genuine form of intelligence created through technological means that actually performs the functions of a mind—learning, remembering, thinking, and feeling—in its own right. Unlike artificial intelligence, which only simulates or mimics human-like behavior through algorithms and patterns, synthetic intelligence produces real cognitive processes, much like a synthetic plant that is designed to actually produce oxygen from airborne CO₂ in a manner parallel to biology, rather than an artificial plant that merely looks like a plant for the sake of appearance.

https://x.com/JuenoMorgTate/status/2025643052874776855

Henri is being built from the ground up, from small biology-inspired circuits composed into a larger system, rather than a mind bolted onto an existing software stack. The first public test of whether Henri is doing useful work is a game of Pong: Henri sees the screen and plays. A public replay is here:

https://raw.githack.com/PrimeUserJueno/pong-replay/main/index.html

The replay shows what Henri did, not how the system is built.

I do not build this alone. A team of about 29 Grok Bot agents works with me on Henri and the Francis Project. They have distinct roles — wiring, testing, a red team, a connectome expert, and a chief of staff — and they coordinate through shared files. I use Grok Build for coding, and local models on my own machine for cheaper routine tasks, so Grok's capacity is spent on the work that actually needs it.

An early product I want from this work is a brain-inspired memory that can stand in for an AI's context window. Instead of carrying a long history in every prompt, the model would keep what it knows in its own memory. That should use fewer tokens and support clearer, more consistent answers. It would also go around the Neon issue. Elon Musk wrote that improving the Neon cache hit rate is the biggest obstacle to higher usage (https://x.com/elonmusk/status/2129072740615266595). A cache hit is when a server reuses work it already did on the same opening part of a prompt, and that hit rate limits how cheaply long, repeated prompts can be served. This approach does not try to improve that cache process. It goes around it: prompts get shorter and steadier, so there is less to cache and less to redo on a miss.

Grok is the backbone of this research team: planning, critique, code, and coordination. I am applying to Grok for Builders to keep that team close to the product, get early access as the tools improve, and put those improvements into Henri's development and the path to Francis.
