---
updated: 2026-12-22
---

# Instance Guide

How instances start, how many runs you get each week, and what counts as completing one.

## Instance Start & Readiness Rules

--8<-- "instances.md:ready-rules-list"

## Instance Run Limits { #run-limits }

- Limits are account and unique-ID locked.
- Only one run can be completed per account, per week.
- Additional runs must be completed on other accounts.
- Use `@instanceinfo` to check your remaining runs for the week.
- Run limits reset 06:00 Server Time every **Monday**.


| Instance | Reset | Runs per Week |
|----------|-------|---------------|
--8<-- "instances.md:limit-eternal-bastion"
--8<-- "instances.md:limit-endless-tower"
--8<-- "instances.md:limit-endless-cellar"
--8<-- "instances.md:limit-horror-toy-factory"
--8<-- "instances.md:limit-nidhoggurs-nest"
--8<-- "instances.md:limit-sealed-shrine"
--8<-- "instances.md:limit-wolfchevs-laboratory"

!!! warning "Anti-Circumvention Policy"
    Attempts to bypass these mechanics will result in all associated accounts banned.

## Completion
Instances require **full clears** to unlock subsequent run count up to the limits per week, or you're locked out until reset. If you fail, you cannot run again until reset.

!!! warning "Exit Through the End-of-Dungeon NPC"
    To unlock subsequent runs after a full clear, you **must** interact with the end-of-dungeon
    NPCs to exit naturally. There will **not** be manual resets for people who fail to follow
    mechanics.

### End of Instance Specific UniqueID Unlock Points

| Instance | Unlock Action |
|----------|---------------|
--8<-- "instances.md:unlock-eternal-bastion"
--8<-- "instances.md:unlock-endless-tower"
--8<-- "instances.md:unlock-endless-cellar"
--8<-- "instances.md:unlock-horror-toy-factory"
--8<-- "instances.md:unlock-nidhoggurs-nest"
--8<-- "instances.md:unlock-sealed-shrine"
--8<-- "instances.md:unlock-wolfchevs-laboratory"

### Run Statistics
When the final boss dies, a copy of every party member appears at the exit showing their **Damage Dealt**, **Damage Taken**, **Heal Done**, **Heal Taken**, **Deaths** and **Mob Kills** for the whole run. The stats stay up for a few minutes before the instance closes.

### Timer Ranking

Each instance keeps a ranking of its 3 fastest party times, listed with names, the party name and the date of the clear. View it from the **Ranking** option at the instance's entrance NPC.

- A name can only appear once.
- The timer starts when all party members type `!ready` in Endless Tower, Endless Cellar, Eternal Bastion and Wolfchev's Laboratory. In Horror Toy Factory, Sealed Shrine and Nidhoggur's Nest, it starts when the party leader starts the run.
- The timer ends when the last boss is killed.

!!! note "In Testing"
    The ranking is being tested and gives no rewards.

## Blocked Items and Skills

- Bubble Gum will not affect drop rates
- Vending
- Warp Portal