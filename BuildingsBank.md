# Buildings - Bank

The Last War Bank is used for secure storage of raw materials and, under certain conditions, also pays good interest.

The interest rate depends on the distance to the player with the most points. The top player has an interest rate of -15%. Interest increases for weaker players up to +10%. The Interstellar Trade research increases interest rates by 0.5%, but cannot exceed the 10% cap.

Deposited raw materials are credited only once per day; only when credited can they be withdrawn again. It always happens at the moment you first clicked the bank link. Therefore the booking time may differ across planets.

Due to a bug, the bank does not notice when it has been expanded — you must always visit the bank after upgrading it for it to register the upgrade.

Bank capacity: 4000 * n^2 - 3000 * n + 9000

Costs:
 - Iron: ?
 - Crystal: {if (n=1) 2000; else 2500 * n^2 + 2000}
 - Frubin: 0
 - Orizin: 0
 - Frurozin: ?
 - Gold: 0

Required energy: 5

Points: n * 35

Requirements:
 - [Headquarters](BuildingsHeadquarters) 3
 - [Interstellar Trade](ResearchInterstellarTrade) 1
