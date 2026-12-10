# IT 6451 – Software Agents and Swarm Intelligence
## Past Paper (May 2026 / B17) — Answers based on the B18-2026 lecture slides

Every answer uses the definitions and examples from the lecture slides (*Software Agents and Swarm Intelligence-B18-2026*). Each answer cites slide numbers so you can check it. Answers marked **[Not in slides]** go beyond the deck. In those answers, the outside material is kept short and is linked back to the slides.

---

## Question 1 — Complex Systems and Complexity Science

### Q1 (a)(i) [3] Why the human body is a complex system, with three characteristics and examples

**Why it is a complex system (Slides 8, 9, 21):** The human body has **many entities**, such as the brain, heart, lungs, kidneys and cells. These entities are **distributed, interconnected and dynamic**, and they work under a lot of **uncertainty**. Classical techniques cannot model it, but the body still remains **stable**.

**Three characteristics, with examples:**
1. **Emergent property (Slides 14, 21).** When a germ enters the body, antibodies emerge. This global property comes from interaction between components, and it was not present in any one of them at the start.
2. **Self-organisation, adaptation and resilience (Slide 15).** Antibodies organise themselves against a germ without a central controller. A body can also adapt to abuse, as in the slide's alcohol-addict example.
3. **The system survives when parts are removed. It is complex, not just complicated (Slide 12).** A person can live with one kidney removed, and the death of some neurons does not stop the brain.

*(Other characteristics you could use: the butterfly effect, where a small local infection causes a whole-body fever (Slide 14); and multiple ways of reaching the same goal (Slide 14).)*

### Q1 (a)(ii) [3] How Complexity Science and AI benefit each other

- **Complexity Science helps AI:**
  - Complex systems cannot be modelled by classical maths and science, but they *can* be modelled by **Agent Technology in AI** (Slide 8). This gave AI a new paradigm beyond ES, ANN and GA (Slides 7, 26, 30).
  - Complexity Science gives a **new definition of intelligence** as an *emergent property* of interaction between neurons, instead of something stored as rules or data (Slide 20).
  - Multi-agent systems borrow features from complex systems: emergence, self-organisation and the butterfly effect (Slides 98, 119).
- **AI helps Complexity Science:**
  - AI is the tool used to model and manage complex systems, together with IT, SE and DS (Slide 16).
  - AI is also turning man-made machines into complex systems: *"most modern machines are becoming complex systems, thanks to AI"* (Slide 13).
  - AI contributed parallel computing (ANN), distributed computing (agents) and evolutionary computing (GA, MAS) back to computer science (Slide 26).

### Q1 (a)(iii) [3] How Classical Science and Complexity Science handle situations differently, with examples (Slide 18)

| | Classical Science (Newton, Einstein) | Complexity Science (Prigogine) |
|---|---|---|
| View of the world | The world exists independently of us. Systems do not change while the theory is applied (g = 10 m s⁻²). | The world depends on our actions, such as climate and war. |
| Predictability | Permanent and predictable. *"In 3 hours we can go to Kandy from Katubedda."* | *"Things with the same conditions are still unpredictable."* Examples: water boiling, seeds germinating, eggs in an incubator. Everything happens when the conditions are met. |
| Equilibrium | When a system is disturbed, it returns to the same equilibrium point. | The system is *far from equilibrium*. After a landslide, the environment settles into a **new** state (Slide 15). |
| Handling uncertainty | Simplify the situation and remove uncertainty. | Accept uncertainty as normal and exploit it as an opportunity (Slide 19). |

### Q1 (b) True/False with justification

**(i) [3] "1+1<2" is limited to natural systems and cannot be programmed for machines. FALSE.**
On Slide 12, "(1+1)<2" means that the sum of individual performances is less than collective performance. Slide 13 says that *"most modern machines are becoming complex systems, thanks to AI"*. Multi-agent systems achieve this in software: a loosely coupled network of agents solves problems *"beyond the individual capacities"* of each agent (Slide 94). The slides' examples are the masons exercise (Slide 95) and the fractions solved by a multi-agent system (Slide 117).

**(ii) [3] A complex system can be manipulated to show the butterfly effect at a desired point. TRUE.**
Slide 11 says *"We can manipulate complex systems by adding/removing/modulating entities [and] connections."* Slide 160 says you can introduce or remove nodes, introduce links, or **create an event** (the Arugam Bay example) to get the result you want. Slide 132 shows how **communication, coordination and negotiation** direct the effect to a chosen remote location. The water example directs water to downstream tanks. Because the system is uncertain, you can create the conditions for the effect, but you cannot guarantee it exactly.

**(iii) [3] The theory of complex systems is motivated by unpredictability in real-world situations. TRUE.**
Real-world systems have many entities and are dynamic, interconnected, distributed and **uncertain (unpredictable)**. Such systems *"cannot be modeled by classical techniques"* (Slide 8). This led to Complexity Science (Prigogine), where *"things with the same conditions are still unpredictable"* (Slide 18).

**(iv) [3] Many man-made systems are becoming complex rather than complicated. TRUE.**
A complicated system stops working when a part is removed: take the air filter out of a car engine and it fails (Slide 12). A complex system survives and evolves. Slide 13 compares a bird with an aircraft and concludes that *"most modern machines are becoming complex systems, thanks to AI"*. The trends of ubiquity, interconnection and delegation point the same way (Slides 22–27).

### Q1 (c) Explain using complexity concepts

**(i) [2] NaCl has different characteristics from Na and Cl.** This is an **emergent property**: *"Features of constituents are not the feature of the resultant entity."* Sodium is toxic and chlorine is toxic, but NaCl is food (Slides 13, 14). The new property comes from the interaction between them.

**(ii) [2] After a revolution, a leader can emerge from a remote location.** This combines the **butterfly effect (non-linearity)** and **emergence**. A small disturbance in one place can cause large changes at a remote place. The slides' example is D.B. Wijetunga becoming president after the assassination of Premadasa (Slide 14). The leader emerges from interaction among many people, not from a fixed hierarchy (Slide 14). The slides also note *uncertainty creates opportunities* for another entity (Slide 14).

---

## Question 2 — Trends in Computing and Rational Agents

### Q2 (a)(i) [3] Why interconnectivity is the most influential single trend (Slide 25)

- The world is now more connected, both devices and people, than ever before. The Internet, LAN/WAN, Wi-Fi, Bluetooth, fibre, mobile phones and even EEG (mind–machine) all provide this connectivity.
- Interconnectivity is itself **a feature of complex systems** (Slide 25). It is needed for **interaction**, and interaction is what produces emergence and the butterfly effect (Slides 21, 119). Slide 21 notes that *"interconnectivity is common"* to all of them.
- The other trends depend on it. **Ubiquity** and cloud need networked devices (Slide 23). **Delegation** and multi-agent teamwork need agents that can communicate (Slides 27, 119).

### Q2 (a)(ii) [3] Milestones of computing from the user's viewpoint, and IoT as ubiquitous computing

**Milestones from the user's viewpoint (Slide 23):**
1. One computer, many users: the mainframe or minicomputer era.
2. One computer, one user: the PC era.
3. Many computers, one user: ubiquitous computing.
4. Many computers, many users: cloud computing.

**Is an IoT solution a ubiquitous computing application? Yes.** Slide 22 lists *"Ubiquity (IoT)"*. Ubiquitous computing means *computing is everywhere*: at home, in the office and on the farm. Cheaper processing power has been placed into devices and locations (Slide 23).

**Special requirements:**
- *"Devices/locations should be intelligent"* (Slide 23).
- Interconnectivity between devices (Slide 25).
- Support for the distributed nature of complex systems: *"Ubiquity supports distributed nature in CS"* (Slide 23).
- Examples: a smart farm, or the smart classroom from Slides 24 and 49 with its smart board, projector, lights, fans, air conditioning, windows and doors.

### Q2 (a)(iii) [3] How AI improves that IoT solution

Using a smart agricultural IoT solution as the example:
- **Intelligence (Slide 26):** smart sensing, decision-making, prediction and communication.
- **Delegation and autonomy (Slide 27):** devices make decisions themselves without human intervention, for example switching irrigation on.
- **Mobile agents (Slide 176):** mobile agents move between agricultural IoT gateways to collect soil moisture, temperature and crop-health data. They make **local decisions** about irrigation and fertiliser.
- **Multi-agent coordination (Slides 100–102, 126–127):** each sensor or device becomes an agent. The agents coordinate so that resources such as water are not wasted, and the system stays robust if one device fails.

### Q2 (b) True/False with justification

**(i) [3] Popular agent features such as proactivity can be classified under THREE main features of an agent. TRUE.**
Under **Adaptivity**, Slide 35 lists three: **Reactive** (priority for the master), **Proactive** (acts without instruction) and **Learning**. Proactivity is therefore one of the three adaptivity features. Adaptivity sits alongside the other agent characteristics: situatedness, working for a master, autonomy, low resource use, sociability and mobility.

**(ii) [3] A domestic vacuum-cleaner agent should operate in a mix of simple and complex environmental conditions. TRUE.**
A home has both easy and hard task-environment properties (Slides 63–65):
- It can be **partially observable** because of dust, darkness and furniture.
- It can be **stochastic and dynamic**: pets and people move, and things get spilled.
- It is **sequential**: the robot must remember areas it has already cleaned.
- Some parts are simple: an empty room is close to static and fully observable.

Slide 66 says that each of the harder options needs extra design effort, such as better sensors, memory and prediction. The agent must handle both kinds of condition.

**(iii) [3] The Turing Test and rationality testing address the same concerns. FALSE (Slide 59).**
The Turing Test is an **imitation test**. The machine is compared with a human, and that human could be "an idiot", so the result depends on who is chosen. Rationality testing **carefully defines** the agent's knowledge and goal, the input and output settings and the performance measure, and then evaluates it with a special method (Slides 52, 56). Rationality testing is therefore the more powerful measure of intelligence.

**(iv) [3] Agent programming involves defining a percept sequence for a desired action. TRUE.**
Slide 50 defines agent programming as *percept sequence → action*. Each element of a percept sequence has a corresponding action by the agent (Slide 41). The example on Slide 50:
- *"Right lane clear → overtake"* is not rational.
- *"Right lane clear, dotted line, signal → overtake"* is rational.

The design of the percept sequence decides whether the action is the right one.

### Q2 (c) [4] PEAS for a domestic smart security camera agent, a weak scenario, and how to improve its rationality

| PEAS | Smart Security Camera (domestic) |
|---|---|
| **P**erformance | Correct detection of intruders, few false alarms, timely alerts, privacy, uptime, low cost |
| **E**nvironment | Home entrances, garden, rooms, day and night lighting, rain and dust, family members, pets, visitors, Wi-Fi |
| **A**ctuators | Pan/tilt motor, recording, siren or light, push notification or SMS to the owner, door-lock trigger |
| **S**ensors | Camera (with night/IR mode), microphone, motion (PIR) sensor, clock, door sensors |

**Weak scenario:** At night, or in rain, the environment is **partially observable** (Slide 63). Slide 65 notes that the camera *"activates when motion is detected"*. A **simple reflex** rule such as *IF motion THEN alarm* (Slide 70) will treat the family dog or a waving tree branch as an intruder. This gives many false alarms and a low performance measure, so the camera is not a rational agent. The weakness lies in its **percept sequence (input setting)** and its **built-in knowledge** (Slide 52).

**How to improve rationality:**
- **Improve built-in knowledge and add learning (Slide 57).** Learn the faces of family members, the pet and normal daily patterns.
- **Information gathering, the "looking" action (Slide 58).** Zoom in, use IR, or check a second sensor before raising the alarm.
- **Move up the agent hierarchy (Slides 72–74):**
  - A **model-based** agent tracks the state of the world, for example that the pet is outside at night.
  - A **utility-based** agent weighs whether it is worth alarming the owner, trading security against nuisance.
- **Better sensors** for partial observability (Slide 66).

---

## Question 3 — Multi-Agent Systems

### Q3 (a)(i) [3] How MAS differs from other AI technologies, and how Complexity Science gives MAS this feature

**Distinct feature (Slides 20, 98, 94):**
- In ES, ANN and GA, *"all AI intelligence is storable"*: it exists beforehand as rules, weights or data.
- In a MAS, intelligence is **emergent**. It arises from the **interaction** of a loosely coupled network of agents, and the solution goes beyond the capacity of any single agent. *"From 0 knowledge to some knowledge can be produced"* (Slide 94).
- A MAS uses the *most natural way of problem solving*: identify the task, allocate it, and work as a team, rather than following an algorithm (Slide 101).

**Contribution of Complexity Science:**
- Complexity Science shows that global properties such as emergence, self-organisation and the butterfly effect come **from interaction among many entities** (Slides 14–15, 20).
- A MAS reproduces this by modelling each entity as an agent. Interaction is made possible by the three essential features: **communication, coordination and negotiation** (Slide 119).

### Q3 (a)(ii) [3] Features of MAS and overall system performance (Slide 102)

- **Loosely coupled networks** give **extensibility, maintainability and robustness**:
  - Agents can be added or removed flexibly.
  - The system can be maintained while it runs, because other agents take over.
  - *"A meeting can start with any number of agents"* (Slides 95, 102).
  - When some neurons die, the remaining neurons rearrange the network (Slide 95).
- **Parallel execution** gives **computational efficiency**, because tasks run in parallel (Slides 102, 104).
- **Beyond individual performance** gives **reliability**: *"goes beyond individual opinion"* (Slide 102). The MAS solves problems *beyond the individual capacities or knowledge of each problem solver* (Slide 94). For example, five masons produce more than five times one mason's output (Slide 95).

### Q3 (a)(iii) [3] Is Agentic AI a novel approach to MAS?

**Only partly.**
- Agentic AI frameworks (LangChain, LangGraph, CrewAI, n8n) appear on Slide 79 as **agent platforms**, alongside older platforms such as JADE, NetLogo and SPADE. They are new tools for an old idea, not a new kind of MAS.
- Slide 133 shows that many Agentic AI systems use **orchestration (centralised)** or **hierarchical (supervisor–worker)** architectures. In these, one master agent assigns the work.
- Slide 133 also says that only the **decentralised (peer-to-peer)** architecture, where autonomous agents negotiate directly, *"is a real MAS solution"*.
- So Agentic AI is novel in its technology, because it uses LLM-based agents. It is a true MAS only when the agents are loosely coupled and interact to produce emergent solutions (Slides 94, 98).

### Q3 (b) True/False with justification

**(i) [3] Peer-to-peer and broadcasting are essential communication strategies for implementing distinct MAS features. TRUE.**
**Communication is essential** in a MAS. Emergence, the butterfly effect, self-organisation and adaptation all result from communication, coordination and negotiation (Slide 119). Peer-to-peer and broadcasting are two of the three main ways to send a message; blackboard is the third (Slide 121):
- **Peer-to-peer** is between two parties, secure, and can be synchronous or asynchronous. It supports negotiation and contracting.
- **Broadcasting** reaches many agents at once and is synchronous. It supports announcements to the whole system.

**(ii) [3] Both coordination and negotiation are essential to a travel-planning MAS. TRUE.**
*"Communication alone cannot guarantee quality of a solution"* (Slide 126).
- **Coordination** ensures that the flights, hotels, taxis and conference registration all fit together without waste. It satisfies global constraints and puts the right agent on the right task (Slides 34, 127).
- **Negotiation**, which is bargaining with constraint relaxation, resolves conflicts such as budget against hotel price and helps the agents reach a consensus (Slide 131).

Travel planning is used throughout the slides as a MAS example (Slides 11, 48, 113).

**(iii) [3] An ontology-driven approach is the most appropriate design for a disaster-management MAS. TRUE.**
Slide 109 states that the request/resource/message-agent architecture *"does not work when request/resource agents cannot be clearly identified"*. Its examples are *organizing a trip, shramadana, **disaster management***. The **ontology-based architecture** fits better for three reasons (Slides 112–113):
- It describes the situation in terms of **entities, tasks and locations**, such as affected areas, hospitals, police, the army, transport and weather.
- It assigns an agent to each entity.
- It gives every agent a **common ontology** of shared knowledge, while each agent can keep a personal ontology.

**(iv) [3] As with ANNs, more agents means better MAS performance. FALSE.**
*"When designing a MAS, we should be mindful to introduce a lesser number of agents to limit unnecessary message passing"* (Slide 117). Slide 113 also says *"Make sure that agents are not flooded with unnecessary message passing."* More agents create more message traffic (Slide 171). Organisational coordination also *"does not scale well"* and can create bottlenecks (Slide 129).

### Q3 (c)(i) [2] How the new approach to text processing differs from RNN and LSTM **[Not in slides]**

The newer approach is **Transformers and LLMs** such as ChatGPT (Slide 157).
- **Transformers** use **self-attention**. They look at all the words of a sentence **in parallel** and capture long-range dependencies.
- **RNNs and LSTMs** process words **one by one**, so they are slow to parallelise and weaker on long contexts.

### Q3 (c)(ii) [2] How another AI technology did parallel text processing before that

**Multi-agent systems (Slide 118).**
- Each word of a sentence is modelled as an **agent**, and the meaning of the sentence **emerges from interaction among the word-agents**. Slide 10 says *"The meaning of a sentence comes from interaction among words."*
- Adding a new word-agent can change the meaning produced by the earlier agents (Slide 118).
- Agents run in parallel (Slides 102, 104). The MSc project **MASMT**, a multi-agent machine-translation system built on MaDKit (Slide 90), is the course's example.

---

## Question 4 — Mobile Agents (Lecture 9)

### Q4 (a)(i) [3] Is a medical doctor a mobile agent?

**Yes.**
- A mobile agent moves to a remote location to get **easier, cheaper or better access to resources** for its work (Slide 47). It moves **computation to the data** (Slide 161). It carries very few belongings itself, like the batchmate with only soap, toothpaste and a towel (Slide 161).
- A doctor who goes to the patient or ward carries little. The doctor **uses the resources at that location**: the patient, the clinical records, the equipment and the nurses. Slide 174 gives *"Doctor coming to patient"* and *"sending an ambulance to a patient"* as examples of mobile-agent robustness.
- Compare this with the **postman**, who is *not* a mobile agent. *"He does not use any resources at the remote location"* (Slide 169). *"MA involves not only traveling but also the use of resources"* (Slide 169).
- A doctor who only works in their own consulting room, where patients come to them, acts more like a stationary agent in a MAS.

### Q4 (a)(ii) [3] Mobile-agent and multi-agent solution for an electronics company's after-sales repair

- **Mobile agent, for robustness and fault tolerance (Slide 174):** *"When a system is malfunctioning (washing machine), sending a mobile agent to the location is more practical than taking the WM to a workshop."*
  - A diagnostic mobile agent is sent to the customer's device or home gateway.
  - It runs tests there using local resources.
  - It reports the result or fixes software faults, then returns to its home host (lifecycle on Slide 166).
  - On its **return trip** it can be given extra jobs, which is online extensibility (Slide 173).
- **MAS:** customer, booking, technician, spare-parts and warehouse agents **communicate, coordinate and negotiate** over repair schedules and parts (Slides 119–131).
- **Hybrid (Slides 177–178):** the MAS coordinates the company's workflow. Mobile agents travel to service centres and warehouses to collect parts and technician availability, as in the supply-chain mobile-agent application (Slide 176).

### Q4 (a)(iii) [3] Is mobility redundant when the mobile agent runs in the cloud?

**No, mobility is not fully redundant.** Slide 47 raises this question.
- If all data and services sit in one cloud, some reasons to migrate disappear, because the resources are already in one place.
- Mobility is still useful in several cases:
  - **Data stays distributed** across edge, IoT and hospital systems, so moving computation to the data is still cheaper (Slides 161, 176).
  - **Network traffic is reduced**, because small code is sent instead of large data (Slide 171).
  - **Delegation is asynchronous**: the user can disconnect while the agent keeps working (Slides 162, 172).
  - **Real-time systems** benefit from having the agent close to them (Slide 172).
  - **Heterogeneous environments** are supported, from PCs and mobile devices to different clouds (Slides 161, 174).
- The cloud acts as one more host that the mobile agent can visit.

### Q4 (b) True/False with justification

**(i) [3] The lifecycle of a mobile agent and of an agent in a MAS are similar because both are agents. FALSE.**
Both have basic stages such as initialise, execute, suspend, restart and terminate. These are managed by the agent platform (Slide 77), and every agent *activates, executes and terminates* (Slide 35). The mobile-agent lifecycle adds stages that MAS agents do not have (Slides 166–167):
- **Dispatch**, **migration** between hosts, and **return and reporting**.
- **Cloning**.
- **Persistent** agents suspend on one node and restart from the same point on another node. **Task-based** agents restart from initialisation at each node.

A MAS agent is *"bound to a particular HW/SW environment"* (Slide 161), so it never goes through migration.

**(ii) [3] The extensibility of MAS and mobile-agent solutions depends on quite different factors. TRUE.**
- **MAS:** extensibility comes from **loose coupling**: agents can be added or removed flexibly (Slide 102). But MAS agents are bound to resource locations, so *"MAS needs a specific location for any repair"*. Slide 173 compares this to a bed-ridden person who cannot be treated easily.
- **Mobile agents:** extensibility comes from **online extensibility while running**. An agent can be given a pick-up job on its return trip, and new agents can simply be **copied or cloned** (Slide 173).

**(iii) [3] The navigation model is more important than the security model because it gives the agent access to the remote location. FALSE.**
Both are core models of a mobile agent (Slide 162).
- **Navigation** chooses the hosts, the route and when to migrate (Slide 168). If it fails, the agent does not reach its target. Slide 170's example is an aircraft that crashes because of inadequate fuel.
- **Security** handles authentication and authorisation, and protects hosts from malicious agents and agents from malicious hosts (Slide 163). If it fails, a virus can infect the agent (Slide 170), or the agent can access confidential files.
- Reaching a location is useless, and dangerous, if the agent or host is compromised. Neither model ranks above the other.

**(iv) [3] Mobile agents are more appropriate than MAS agents for interacting with real-time systems. TRUE.**
Slide 172 says *"Installing a mobile agent close to a real-time system (satellite) may prevent delays caused by network congestion."* The slide compares this to using a motorbike to pass a heavy-traffic stretch. A MAS agent must pass many messages over the network, often synchronously (Slides 171–172), which adds delay.

### Q4 (c) [4] How MAS technology models real-time data mining and classification (Slides 135–143)

1. **Why it is needed (Slide 136):** Current data mining works on static data. Internet-scale markets produce data that keeps changing.
2. **Treat it as an allocation problem (Slide 137):** data is allocated to clusters as it arrives. Agents reconsider existing clusters or form new ones.
3. **Two agent types, linked through an ontology (Slides 135, 139):**
   - **Record agents**, such as Apple, Banana and Beef.
   - **Cluster agents**, such as Fruits, Vegetables and Meat.
   - The ontology defines the attributes, the **Record Valuation Rule** and the **Cluster Valuation Rule**.
4. **Negotiation (Slides 140–141):**
   - Each new record gets an agent.
   - The record agent evaluates clusters using the Cluster Valuation Formula and applies to the attractive ones.
   - Cluster agents evaluate each applicant using the Record Valuation Formula and send offers if the record increases their value.
   - The record agent accepts the best offer.
   - If no cluster suits it, the record agent proposes a **new cluster** with other records.
5. **Self-organisation and evolution (Slides 142–143):**
   - Records leave old clusters and form new ones whenever this raises the overall value of the system.
   - Changed clusters start new negotiation rounds.
   - The process continues until no change adds value, or time runs out.
   - Out-of-date records are dropped, which the slides call **evolution**.
6. **Microeconomic models (Slides 154–156):**
   - The **club model** charges fixed fees and is egalitarian, giving many small clusters.
   - The **shareholder model** is elitist and separates rich records from poor ones.
   - The **tax model** enables evolution by charging inactive agents.

Applications include **fraud detection**, early attack detection and security pattern recognition (Slides 10, 134).

---

### Where these answers differ from the earlier QA draft
- **Q2(a)(ii):** the milestones now follow the slides' *user viewpoint* on Slide 23 (one computer to many users, through PC, ubiquitous and cloud). The draft used the evolution of programming languages instead.
- **Q3(a)(iii):** added the slides' point that only decentralised, peer-to-peer agent systems are "real MAS" (Slide 133). Agentic frameworks are listed as platforms on Slide 79.
- **Q3(b)(iii):** justified directly from Slide 109, where the request/resource architecture fails for disaster management.
- **Q3(c)(i):** marked as outside the slides. The draft presented it as course content.
- **Q1(a)(iii):** now uses the slides' own examples: Kandy in 3 hours, water boiling and germinating seeds (Slide 18).
- Slide citations were added to every answer.
