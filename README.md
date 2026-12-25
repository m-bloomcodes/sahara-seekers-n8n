# Sahara Seekers – Desert Safari Recon 🏜️

A multi-agent AI simulation built in **n8n** for the Artificial Intelligence course at the University of Sharjah.

A **drone** and a **jeep** work together to find four Arabian desert species on a 6×6 grid while avoiding hidden quicksand.

## How it works
- **Drone (logical agent):** scans 3×3 areas, senses "Soft Sand" next to quicksand, and uses inference rules (R1–R4) to prove each cell Safe, Dangerous, Blocked or Unknown.
- **Jeep (search agent):** uses **A\*** search (Manhattan heuristic) to plan the cheapest route to the nearest unseen animal, driving only on proven-safe cells.
- **Loop:** animals move → drone scans → jeep plans → status switch (COMPLETE / BLOCKED / CONTINUE / MAX_ROUNDS).

## Run it yourself
1. In n8n, open **⋯ → Import from File** and choose `Sahara_Seekers_Workflow.json`.
2. Click **Execute workflow**.
3. See the results in **Mission Report** and the visual **Mission Replay Map**.

**Seed:** in the "Generate Desert Reserve" node, `SEED = 0` uses the original fixed start positions; any other number gives seeded random start positions (default: 7).

## Concepts
Rational agents (PEAS) · Knowledge-based agents · Propositional inference · A* search · Prompt engineering with n8n's AI builder

Contributors: Maryam Abdul Azeem
              Youmna Feroz Khan
              plus one