🧬 Monodromy Loom
*********************

Take a polynomial whose coefficients depend on a parameter, and walk that parameter slowly around
a closed loop.  The roots move as the parameter moves — and when the parameter loop
encircles a place where two roots
*ollide, the roots come back permuted.  That permutation is what we call monodromy:
Galois action, made visible as a literal braid of tracked solution paths.

.. image:: monodromy_loom.png
   :width: 92%
   :align: center
   :alt: five solution strands of x^5-5x-c braiding into a 5-cycle as c loops four branch points

Every strand above is one root of :math:`f(x;c) = x^5 - 5x - c`, plotted in 3-D as
:math:`(\operatorname{Re} x,\ \operatorname{Im} x,\ \theta)` where :math:`\theta` is the loop angle
running :math:`0 \to 2\pi`.  As :math:`c` circles once around all four branch points, the five roots
weave through one another and land in a single 5-cycle, the generator of the family's Galois
group.  The four white star-bursts are near-collisions, where the loop comes close to a branch
point and a pair of strands nearly touches.

The strands are not uniform ribbons.  Their brightness and width are the adaptive-precision
tracker's own diagnostics, streamed from a
:class:`~bertini.tracking.observers.amp.PathDataCollector`.  Near a pinch the Jacobian is nearly
singular, so the tracker's step size collapses and it piles up tiny steps to inch past,
where the strand flares and swells.  The solver works hardest where the
numerics is hardest.

The braid is the monodromy representation of the parameterized family near this branch point.  Reading the
permutation off the strands recovers the Galois group of :math:`f(x;c)` over
:math:`\mathbb{C}(c)`.  The same loop-tracking is the engine behind monodromy methods in
numerical algebraic geometry (decomposing solution sets, certifying trace tests).  What makes it
a showpiece here is that the picture depicts three stories at once — the algebra (the braid), the
geometry (the branch points the strands must wind around), and the numerics (the adaptive tracker
sweating at every collision).


Consider another example, a cubic function :math:`f(x;c) = x^3 - 3x - c` with two
branch points, at :math:`c = \pm 2`.  Loop one of them and exactly two roots swap — a single
transposition — while the third travels straight through, untouched:

.. image:: monodromy_loom_teaching.png
   :width: 85%
   :align: center
   :alt: three strands of x^3-3x-c; two swap around one branch point while the third rides straight

The two swapping strands (magenta and gold) cross at the glowing branch point at :math:`\theta=\pi`
— note how they brighten and thicken there as the tracker fights the near-collision — and their
start rings at the base map to each other's end stars at the top.  The calm strand keeps its place.
That is monodromy in one picture; the quintic is the same lesson, louder.

Bake the entire loop into a single homotopy by making the coefficient a function
of the path variable, :math:`c(t) = \text{center} + \text{radius}\cdot e^{\,i(\theta + \varphi)}`
with :math:`\theta = 2\pi(1-t)`.  Then one continuous track per strand — from :math:`t=1` (the start
configuration) to :math:`t=0` (the loop closed) — traces the whole loop, and the path variable maps
straight onto the loop angle:

.. literalinclude:: monodromy_loom.py
   :language: python
   :start-at: def loom_homotopy(
   :end-at: return sys

Tracking every strand and capturing its trajectory is then a
:class:`~bertini.AMPTracker` with a
:class:`~bertini.tracking.observers.amp.PathDataCollector` attached, once per root:

.. literalinclude:: monodromy_loom.py
   :language: python
   :start-at: def track_loop(
   :end-at: return strands, roots

The rest — resampling the strands, colouring by step-size stress, and finding the pinches — is
plotting; see :download:`monodromy_loom.py <monodromy_loom.py>` in full.


The complete script, to run yourself: :download:`monodromy_loom.py <monodromy_loom.py>`
(``python monodromy_loom.py``).

AI disclosure
===============

I wrote this using the help of agentic AI.  This one was me wanting to
generate a beautiful depiction of monodromy.  I'm having fun experimenting
and creating, doing my best to make high-quality
beautiful mathematical software and art, and explain it.
My dreams are big, and using AI is helping.
