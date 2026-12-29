<img src="images/hero.png" alt="Home server: one small computer in a TV cabinet, looking after two people and one fluffy dog." width="100%">

# Our home server

This is the small computer that quietly does jobs for my wife and me. It keeps our books and recipes, runs the lights, blocks ads and reminds me when I've broken something.

This page is the tour. The setup files stay private.

## What it does for us

- **Books and audiobooks** in one library of our own.
- **Recipes and shopping lists**, so dinner has a plan.
- **A smart home** that works from a phone or a screen on the wall.
- **Fewer ads** on the devices at home.
- **A nudge to go camping**: it watches for a free campsite and pings my phone.
- **Small chores**, like editing PDFs and converting files, done at home.

## How it fits together

<p align="center"><img src="images/how-it-fits.png" alt="We reach shared apps through a front door that asks who we are. Some things only work inside the house. One small computer is split into apps, smart home, ad blocker and AI helpers, with automatic backups behind it." width="600"></p>

## The toolbox

| Tool | Why it's here |
|---|---|
| Proxmox | Splits one computer into several tidy ones |
| Docker Compose | Each app is a short recipe I can rebuild |
| Arcane | A friendly screen for looking after the apps |
| Home Assistant | The brain of the smart home |
| AdGuard Home | Blocks ads before they load |
| BookOrbit | Our books and audiobooks |
| Mealie | Recipes, meal plans and shopping lists |
| SparkyFitness and openGym | Health and gym tracking |
| BentoPDF and Transmute | PDF and file chores |
| camply | Looks for campsites |
| Homepage | One start page for the apps |
| Beszel | Shows how hard the server is working |
| Pushover | Tells my phone when something needs me |

## The machine

| Part | What's inside |
|---|---|
| Computer | Dell OptiPlex 7000, a small office desktop |
| Processor | Intel Core i7-12700, 12 cores and 20 threads |
| Memory | 32 GB DDR4 |
| System drive | 512 GB NVMe |
| Storage | A 5 TB and a 2 TB drive |
| Graphics | Built-in Intel UHD 770 |

And how it's shared out:

| Machine inside | Cores | Memory |
|---|---|---|
| Apps | 8 | 20 GB |
| Smart home | 2 | 4 GB |
| AI helpers | 2 | 4 GB |
| Ad blocker | 1 | 512 MB |

## A little help from AI

Claude and Gemini help me run it. They share one written rulebook:

1. Look first, change second.
2. Ask before stopping, restarting or deleting anything.
3. Never type a password. That is my job.
4. For risky changes, one does the work and the other checks it.

## What I learned

**Check that the disks are there.** Apps once started before the disks were ready and found empty folders. Now they wait.

**Snapshots have limits.** A virtual machine that holds real disks can't be snapshotted here, so I back up the data itself.

**A TV cabinet is a cosy place. Too cosy.** The processor reached 89 °C. Giving heavy work to the built-in graphics chip and choosing a calmer power setting cooled it down. A later check read 38 to 60 °C.

**"Healthy" is not the same as working.** One app reported healthy after a rebuild and still couldn't do its job. Now the check is the job itself.

**Read before updating.** An app once refused to come back because two settings had new names.

## Next door

The screens we run our home from have their own page: [Home dashboards](https://github.com/nayaksom/home-dashboards).

The room downstairs has one too: [Home theatre](https://github.com/nayaksom/home-theatre).
