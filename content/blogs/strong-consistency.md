---
title: "Why Not Strong Consistency Everywhere?"
date: 2026-07-01
blurb: "A short essay on the tradeoffs that make strong consistency expensive."
---

In the [previous post](https://trevorkask.github.io/blogs/distributed-systems/), we left our bookstore with multiple copies of its inventory. Keeping them consistent sounds like the obvious next step. If someone buys the last copy of *Beach Read*, the next customer should see that it’s sold out, whichever computer handles their request. That’s the promise of strong consistency.

Now imagine we have one computer in Austin and another in Nairobi - both show one book remaining. The connection between them breaks, but customers can still reach each computer. Someone in Austin buys the book and receives a confirmation. A moment later, someone in Nairobi checks whether it’s available.

What should Nairobi say? Its inventory still shows one copy. It cannot reach Austin to check, and waiting a few seconds tells it nothing about whether the book was sold.

We could make Nairobi wait or return an error. That protects consistency, but some customers cannot complete their requests. We could let it answer using its local inventory, but then it might show a book we’ve already sold. Requiring both computers to agree before confirming the Austin purchase would simply make that purchase wait instead.

This is the tradeoff behind the [CAP theorem](https://dspace.mit.edu/entities/publication/dfcb6512-af44-4fc9-8e8b-1a8f28f1b53a): when communication breaks, we cannot guarantee both strong consistency and successful responses to every request. We can preserve consistency, but we must be willing to make some operations unavailable.

For the last book in stock, waiting might be worth it. For its review count, showing an older number is probably fine. The choice depends on what happens when we’re wrong.
