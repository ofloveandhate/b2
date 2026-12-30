✈️ Flight Recorder
**********************

Let's explore what the tracker goes through to get
to singular.  This Flight Recorder films one
hard path all the way to a highly singular endpoint and reads the adaptive-precision
tracker's telemetry, step by step.

The complete script, to run yourself: :download:`flight_recorder.py <flight_recorder.py>`
(``python flight_recorder.py``, with bertini2 5.0 or later).

Our subject is the origin :math:`(0,0)`, where two rose curves :math:`r = \sin(7\theta)` and
:math:`r = \sin(5\theta)` (one randomly rotated so their *only* structured coincidence is at the
origin) meet.  That intersection has **multiplicity 35** — thirty-five homotopy paths pile into the
same point. The difficult of this is *crankable*: raise the rose degrees or tighten the accuracy demand and the
singularity, and the tracker's struggle, get arbitrarily worse.

.. image:: flight_recorder_setup.png
   :width: 98%
   :align: center
   :alt: left, the two rose curves meeting at the origin; right, 35 homotopy paths wandering in to converge on it

Path overview
================================

On the left is the geometry: two roses whose petals all pass through the origin.  On the right is
the solve — all 35 homotopy paths, each a different colour, wandering through the complex plane
from their start points (dots) and converging on the singular target (the ring).  These are the
paths' trajectories, for this plot computed with the **power-series endgame**, which tracks radially
toward :math:`t \to 0`. We chose the PSEG here because unlike the Cauchy endgame it does not sample circles near the endpoints, so each path is a direct descent onto the point.

.. literalinclude:: flight_recorder.py
   :language: python
   :start-at: def record_convergence(
   :end-at: return dict(m=m, n=n, rotation=rotation, multiplicity=multiplicity, trajectories=trajectories)

Instrument cluster
==============================================

Now zoom to a single path and watch its instruments as it descends.  Here we ask for
very tight final accuracy (``final_tolerance = 1e-24``):

.. image:: flight_recorder.png
   :width: 98%
   :align: center
   :alt: a cockpit of tracker telemetry: endgame spiral, precision staircase, condition blow-up, step sizes toward the endpoint and around its circles

Reading the instruments
=======================

* **Cauchy endgame circles** (left).  The Cauchy endgame goes around circles of shrinking radius
  about the singular endpoint; the solution winds as :math:`t \to 0`, which the log-radial plot
  unwinds into a rose of its own, coloured red (far, :math:`|t|\approx 1`) through to violet
  (:math:`|t|\approx 10^{-16}`, almost there).  As of version 5.0, the circles are tracked *as circles*: around them
  the tracker works in log-polar time :math:`w = \log t`, in which a circle is a straight segment,
  so every point it evaluates is on the circle.  The path is drawn as it was tracked: between
  recorded steps, we render the cubic that matches the steps' points and tangents (dense output), in the
  variable each step was taken in, so a step around a circle is drawn along the circle and not as a
  chord.  This is justified because the homotopy really is in circle space, not chord space.

* **Precision** (top right) climbs a staircase from 16 to 30 digits as adaptive
  precision escalates into multiprecision — double precision simply cannot deliver the accuracy the tight
  tolerance demands at this conditioning, so the tracker buys more digits when it must
  (and briefly drops back when it can).

* **Condition number** (middle right) blows up by *thirteen* orders of magnitude as the
  Jacobian degenerates on approach.  This is *why* the precision has to climb.

* **Steps** (bottom right), each as taken and relative to the distance to the endpoint, so
  that steps of every size share one scale: a step toward the endpoint as :math:`|\Delta t|/|t|`,
  a step around a circle as :math:`|\Delta w|`, the angle it turns through.  Each move inward,
  :math:`t \to t/2`, is one step of a half.  Around the circles the steps sit at their largest
  allowed size, with a short one to land on each sample point.  Thousands of steps, in step with
  the shrinking circles, are the price of getting cleanly onto a multiplicity-35 point.

Cycle number is not multiplicity
================================

The path is labelled **cycle number 7**, not 35 — a distinction worth pinning down, because it is
a natural thing to trip on.  *Multiplicity* (35) is a property of the **solution**: how many paths
merge there.  The *cycle number* (7) is a property of **one path's endgame**: its winding, so the
solution behaves like :math:`x(t) \sim t^{1/7}` and it takes seven loops of :math:`t` around
:math:`0` to close.  Under that monodromy the 35 paths partition into **cyclic groups** — a group of
size :math:`c` is :math:`c` paths that cyclically permute, each with cycle number :math:`c`.  Ask
the solver and it is exactly consistent: all 35 paths report cycle 7, i.e. **five groups of 7**, and
:math:`5 \times 7 = 35`.  The endgame never has to wind 35 times; it winds 7, because this path
lives in a 7-cycle.  The author of this finally understood the differnece between cycle number
and multiplicity because of this example.

Data capture
==================

Everything above is streamed from the path's tracker.  Solve with a
:class:`~bertini.tracking.observers.amp.PathDataCollector` asked for on every path
(``solver.observe_paths``), pick the
singular path that escalates precision the most, and read off its trajectory, its tangents and its diagnostics —
:math:`|t|`, condition number, precision, and step size at every step:

.. literalinclude:: flight_recorder.py
   :language: python
   :start-at: def record_hard_path(
   :end-at: precision_digits=int(md.precision_digits), accuracy_digits=int(md.accuracy_digits))

The rest is instrument-panel plotting; see :download:`flight_recorder.py <flight_recorder.py>`
in full.

.. note::

   Raster (PNG) showpiece, regenerated through ``tools/refresh_doc_artifacts.py``; not a doctest.
   Run it directly with ``python flight_recorder.py``.  It is deliberately expensive — a tight
   tolerance on a multiplicity-35 point is thousands of tracker steps in escalating precision — so
   it takes appreciably longer than a tutorial figure.

AI disclosure
===============

I wrote this using the help of agentic AI.  I'm having fun experimenting
and creating, doing my best to make high-quality beautiful mathematical art, and explain it.

--silviana
