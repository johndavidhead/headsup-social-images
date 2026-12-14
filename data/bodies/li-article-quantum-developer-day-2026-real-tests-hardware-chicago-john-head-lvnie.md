# Quantum Developer Day 2026: Real Tests on Real Hardware, with Chicago at the Center

2026-12-07 | https://www.linkedin.com/pulse/quantum-developer-day-2026-real-tests-hardware-chicago-john-head-lvnie/

qBraid held Quantum Developer Day 2026 on Monday, December 7, 2026 at Microsoft 's office in Chicago, built around the theme of quantum in production. For me, the day was informative, and it showed real solutions and tests running on quantum, both in simulation and on real hardware. It also showed just how important Chicago has become to to quantum ecosystem.

AI is doing more of the quantum work
qBraid keynote: quantum in production ( Kanav Setia )

Kanav showed qBraid's AI agents building a quantum simulator that ran 2 to 10 times faster than NVIDIA CUDA Quantum on NVIDIA GPUs, reaching 20 to 70 times better accuracy than D-Wave's best classical method on a single GPU in a preliminary test, and lifting an Airbus forecasting model from 0.52 to 0.82 accuracy in days instead of months. He also announced QubitOS, which packages qBraid's scheduling, queuing and billing back end for companies building quantum computers.

Kanav was clear that the NVIDIA and D-Wave numbers are early and still being checked by both companies. For me, the bigger point is that AI agents are now running real quantum tests in simulation and against real problems, and Kanav's warning about absorbing what the agents produce applies just as much to enterprise AI.

Zapata Quantum : Quantum Pilot and ForShor.ai ( @Jonny Olsen and Yudong Cao )

Jonny explained Quantum Pilot, which matched fault-tolerant quantum applications against 8,000 companies with more than $1 billion in revenue and the roadmaps of 17 hardware makers to produce about 167,000 use cases. Yudong walked through ForShor.ai, an open leaderboard built with the University of Maryland where AI agents submit Shor's algorithm designs for RSA-2048 and every submission is checked with formal proofs in Lean.

When Zapata launched Quantum Pilot in September, I wrote that someone still has to tie its output to a P&L, and that a short list of problems where you already know the dollar value of a 5% improvement is the right place to start. ForShor.ai goes after a different problem, trusting AI-generated research, and a formal proof either checks or it does not.

Real hardware, running in or reachable from Chicago
Quantum Machines ( Dr. Elena Glen, PhD )

Elena runs the lab Quantum Machines which opened at mHUB in March as part of the Illinois Quantum and Microelectronics Park , a sister site to its Israeli Quantum Computing Center, with seven QPUs and seven dilution refrigerators across Tel Aviv and Chicago. Startups can ship in their hardware and test it against calibrated qubits instead of building a lab of their own.

I wrote in August that buying the supply chain and the talent pipeline is a less glamorous strategy than buying qubits, and it is the one that compounds. A shared testbed in Chicago where a startup can validate its parts on real qubits fits that strategy.

IBM ( Hanhee Paik )

Hanhee covered IBM's Nighthawk R2, a square-lattice processor that runs up to 7,500 two-qubit gates, now operating at Hyde Park Labs near the University of Chicago , where partners are seeing more than 20 times faster execution on some workflows. IBM connected it to the DeltaAI supercomputer at NCSA in Urbana two weeks after its November ribbon cutting and ran a molecular simulation across both live at SC26.

For me, a quantum computer running in Hyde Park and wired into an Illinois supercomputer for real chemistry work is the clearest sign from the day that quantum is being used in Chicago today. 

Pasqal ( Loïc Henriet )

Loïc presented Pasqal's March 2026 Nature work with Los Alamos National Laboratory, where 256 qubits reproduced the measured magnetization curve of a real quantum magnet with no fitting parameters, repeated on five machines in three countries. Pasqal's first North American machine, in Sherbrooke, is now on qBraid, and qBraid's agents can reproduce that experiment with cost estimates before any paid machine time.

Matching the measured behavior of a real material is the kind of simulation-against-reality test I want to see more of. Pasqal has also committed more than $65 million to its U.S. headquarters at the IQMP, so this work will have a Chicago address.

Chicago's institutions and the money behind them

Deloitte panel: building quantum companies that last ( Wolfe Tone , Scott Buchholz , Juan Ortiz and Brennan M. Woodruff )

Brennan said quantum venture funding hit just under $4.5 billion in 2025 and 2026 has already passed it, but only one of six quantum public listings this year was a traditional IPO, with the rest going public through SPACs. Juan told founders to bring tax in at formation, document R&D carefully because the IRS audits it often, and model how an ownership change limits the use of accumulated R&D losses.

I called the Global Quantum Forum in July a capital allocation event, and this panel was the founder's side of that same conversation. One traditional IPO out of six matches Brennan's point that few quantum companies have revenue predictable enough for an IPO yet.

NQAC hackathon ( Andrew Lytle )

Andrew gave a first-year update on the National Quantum Algorithm Center at the IQMP, which has about 12 formal R&D partners, and announced the results of the hackathon NQAC ran with qBraid and the Polsky Center's Duality program. It drew 19 entries across drug discovery, more resilient pipes and detecting illicit payments, about 40% of them on real hardware, and Ashkan Nobin and Arvind Honari of SequestBio won overall with a precision oncology model run on IBM hardware.

I have written that Chicago now has an institution whose job is turning business problems into quantum circuits, and 19 teams working real industry problems, with 40% of them on real hardware, is that institution doing its job. Congratulations to SequestBio, Spindle Global and EdCatalyst.

Closing panel: Greg Hedges , Kate Waimey Timmerman , Mack Shwab and Vivek Ramakrishnan 

Vivek put the cost gap at about $5,000 an hour for quantum cloud time against $300 to $400 for GPUs, and shared that Steve Girvin, co-inventor of the transmon qubit, told him AI is teaching him things about error correction he did not know. Kate said quantum companies need to spend more time with the customers who will buy from them, and Mack told founders to be able to explain their company in 30 seconds.

The Girvin story is the clearest example from the day of AI changing quantum research itself. Kate's point matches what I wrote about the BCG quantum spending data in August, that the real shortage is people who can take a business problem and turn it into a quantum circuit.

A great day spent learning the more technical side of quantum.

#QuantumComputing #EnterpriseAI #Chicago #qbraid
