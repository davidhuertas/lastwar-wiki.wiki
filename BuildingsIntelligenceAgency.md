# Intelligence Agency

## Introduction

The Intelligence Agency is a special espionage building that only Noberians can use. It can be used to spy on rival players (in the sense of stealing) or even sabotage them.

Required energy: 4

Points: 4 * n ^ 2 + 10 * n

## Requirements

- [Headquarters](BuildingsHeadquarters) 10
- [Nuclear Power Plant](BuildingsNuclearPowerPlant) 5
- [War Tactics](ResearchWarTactics) 6

The following data is still very recent, as the new Intelligence Agency has not existed for long. As far as is known, Operational Readiness was added.

The Operational Readiness of the Intelligence Agency (also known as GDZ) is a value intended to limit the frequency of GDZ actions. If an action is carried out, readiness is consumed. The only way to become ready again is to let the GDZ rest. 10% / day is restored, which limits extended and very resource-intensive technology theft — which consumes 75% readiness — to approximately once per week per GDZ. In summary:

* The GDZ Operational Readiness is restored at 10% per day.
* The success of an action depends on your own Espionage, Advanced Espionage and Espionage Station, as well as the target's counter-espionage.
* The costs of an action depend on the target's scores.
  These are composed as follows: (*not yet verified*)
   - Sum of research points from the highest research level on the target account.
   - Sum of construction points from the highest construction level on the target planet.

## Actions

### Technology Espionage (Espionage)

Allows you to steal simple enemy research that requires no more than level 14 of the Research Center. If successful, a random research level is copied from one of these technologies from the opponent. The better the opponent's technology level, the higher the cost.

#### Effect

The attacker copies a random research from the target. A research center must be available on the target planet for Technology Espionage.

The researches that can be copied are restricted as follows:
* You can only copy researches that require a Research Center below level 15.
* Researches can only be copied if the Research Center requirements of the attacking planet are met.

#### Requirements

Intelligence Agency 5

#### Success

Success: 18/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 3    | Points * 2.5  | Points * 1.7  | 0             | 0             | 0             | 25%                   |


### Advanced Technology Espionage (Espionage)

Allows you to steal any enemy research. If successful, a random research level is copied from an opponent's technology. The better the opponent's technology level, the higher the cost.

Readiness cost: -75%

#### Effect

The attacker copies a random research from the target. A research center must be available on the target planet for Technology Espionage.

The researches that can be copied are restricted as follows:
* Researches can only be copied if the research center requirements of the attacking planet are met.

#### Requirements

Intelligence Agency 15

#### Success

Success: 6/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 5.8  | Points * 6.9  | Points * 8.8  | Points * 2.7  | Points * 1.8  | 0             | 75%                   |

(From GDZ level 16, the required operational readiness decreases by 2.5% per level to a minimum of 25%)

### Rust Bomb (Sabotage)

When detonated, this chemical bomb disperses a corrosive substance that causes rapid oxidation in metals. A directed detonation in the opponent's Iron Warehouse causes damage of up to 15% of raw materials. The cost depends on the size of the opponent's Iron Warehouse.

#### Effect

Iron is destroyed at the target. (*Batch?*)

#### Requirements

Intelligence Agency 3

#### Success

Success: 45/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| 0             | Points / 41   | 0             | Points / 35   | Points / 43   | 0             | 10%                   |

### Bugserrian Folk Music (Terror)

The sounds with which the Bugserians accompany their war dances are very uncomfortable or almost unbearable for all other races. The exact effects of folk music are not documented, but in any case it drives its listeners mad and causes them to lose control of themselves.

Readiness cost: -3%

#### Effect

Orizin is destroyed at the target. (*Batch?*)

#### Requirements

Intelligence Agency 1

#### Success

Success: 150/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points / 55   | Points / 73   | Points / 65   | 0             | 0             | 0             | 3%                    |

### Fire (Sabotage)

A deliberately ignited incendiary bomb can wreak havoc in an enemy base or disrupt the entire operation. Fire is uncontrollable, so it is difficult to know how much damage is being caused.

#### Effect

* ??? *

#### Requirements

Intelligence Agency 7

#### Success

Success: 30/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 8.2  | 0             | Points * 5.6  | Points * 11.3 | Points * 13.7 | 0             | 15%                   |

### Meltdown (Sabotage)

If an agent succeeds in tampering with an opposing nuclear power plant, a catastrophic accident is inevitable. The power plant is destroyed by a core meltdown.

#### Effect

* ??? *

#### Requirements

Intelligence Agency 12

#### Success

Success: 9/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 7.1  | Points * 6.4  | Points * 4.4  | Points * 2.3  | Points * 3.6  | 0             | 50%                   |

### Super Rust Bomb (Sabotage)

The improved version of the rust bomb is more effective and renders large quantities of iron unusable. The cost depends on the size of the opponent's Iron Warehouse.

#### Effect

Iron is destroyed at the target. (*Batch?*)

#### Requirements

Intelligence Agency 10

#### Success

Success: 18/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 9    | Points * 7.5  | Points * 5.1  | 0             | 0             | 0             | 25%                   |

### Alchemist's Spray (Sabotage)

Thousands of years ago, scientists around the world searched for ways to turn worthless metals into gold. They never succeeded, but they discovered how to do the opposite. With this substance you can quickly and effectively decimate your opponent's gold reserves.

Readiness cost: -10%

#### Effect

Gold is destroyed at the target. (*Batch?*)

#### Requirements

Intelligence Agency 9

#### Success

Success: 45/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| 0             | 0             | 0             | 0             | 0             | Points / 50   | 25%                   |

### Disaster (Sabotage)

Alarm at the power plant, explosion, devastating destruction and immense consequential damage. Such an operation is expensive and risky, but nothing has a more devastating effect. The power plant and all surrounding buildings will be destroyed, half the stored raw materials will be irradiated, and sensitive technology will be destroyed.

#### Effect

* ??? *

#### Requirements

Intelligence Agency 25

#### Success

Success: 5/45 * (10% * Espionage + 30% * Advanced Espionage + 10% * Espionage Station) / Counter-Espionage

#### Costs

| Iron          | Crystal       | Frubin        | Orizin        | Frurozin      | Gold          | Operational Readiness |
|---------------|---------------|---------------|---------------|---------------|---------------|-----------------------|
| Points * 12.3 | Points * 13.9 | Points * 11.7 | Points * 17.9 | Points * 21.9 | 0             | 90%                   |
