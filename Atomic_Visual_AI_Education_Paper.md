# Atomic Visual AI as a STEM and STEAM Learning Environment

**An education paper on offline artificial intelligence, visual experiment, and atomic physics**

Atomic Visual AI  
December 2026

---

## Abstract

Atomic Visual AI is an offline laboratory for atomic, nuclear, and related physics. It runs in a web browser on the student’s own computer. The student does not send answers, sensor readings, or written work to a cloud service. The laboratory combines three things that are usually split apart: a large set of interactive experiments, the mathematics of those experiments written as real formulas, and a small family of local artificial-intelligence tools that help the student find a topic, check a step, choose a next experiment, or watch a search move the real controls.

This paper reads the project as a STEM and STEAM environment. Science is the atomic and nuclear content. Technology is the browser laboratory and the local models. Engineering appears where the student builds a setup, follows a safety function, or reads a risk number as the result of a design. Mathematics is present as the equation the picture is obeying, not as a caption pasted beside an animation. The arts enter through representation: a three-dimensional orbital, a labeled mass spectrometer, a fault tree written in ordinary words, and a diagram whose job is to make a law visible.

The paper describes the curriculum, the five local AI functions, and a way to teach with them. It does not claim measured learning gains. It argues for a kind of educational AI that stays inside the experiment, names the idea it is using, and leaves the student able to check the result against the physics.

## 1. Introduction

Atomic physics is a hard subject to teach from text alone. The electron is not a small planet, a spectral line is not a colored stripe drawn for decoration, and a probability is not a picture of a particle. Students meet these ideas through models that are deliberately incomplete: Thomson’s sphere, Rutherford’s nucleus, Bohr’s orbits, then the wavefunction. A good course has to show both the model and the reason it was replaced.

The same course also has to cross school subjects. Measuring the electron’s charge is science. Building the apparatus in the mind, and later on the screen, is engineering and technology. The equation that predicts the radius or the wavelength is mathematics. Drawing the apparatus so that a classmate can see which part does which job is a visual art in the service of explanation. That crossing is what STEM and STEAM names are trying to point at. The names are useful only if a lesson actually asks the student to do more than one of those things.

Atomic Visual AI was built for that kind of lesson, with one extra constraint. The artificial intelligence has to work without an internet connection and without a remote language model. That constraint changes the pedagogy. The software cannot improvise a paragraph about whatever the student typed. It can search the laboratory’s own text, update a small probability that the student knows an idea, mark the first broken step in a calculation, and move a slider toward a target the student chose. Each of those actions can be explained. Each of them can be wrong in a way the student can notice.

This paper is written for a teacher, a curriculum lead, or a student who wants to know what the project is for. It is not a user manual and it is not a safety case.

## 2. What STEM and STEAM ask of a physics course

STEM names four practices that already live inside physics, even when a timetable splits them into separate periods.

- **Science** is the claim about nature and the evidence for it. In this laboratory the claim is often a historical one: the oil drop measures a smallest charge, the gold-foil experiment requires a nucleus, the photoelectric effect requires a threshold frequency.
- **Technology** is the instrument. A mass spectrometer, a Geiger counter, an MRI scanner, and a browser that can draw a wavefunction are all technologies. The student should be able to say what the instrument measures and what it cannot see.
- **Engineering** is the arrangement of parts for a purpose. A detector needs a shield. A reactor needs a way to remove heat. A risk monitor asks what happens when one pump is taken out of service. The purpose is stated, and the arrangement can fail.
- **Mathematics** is the compact statement of the relation. \(E = hf\), \(1/\lambda = R(1/n_1^2 - 1/n_2^2)\), and a core-damage frequency written as a sum of accident paths are the same kind of object: a sentence that can be calculated and checked.

STEAM adds the arts without turning the physics lesson into a poster project. In this laboratory the art is representation and communication. A student who can only recite an equation has not yet shown that they can draw the situation the equation describes. A student who can only enjoy a picture has not yet shown that they can recover the equation from the picture. The useful artistic demand is that the picture and the sentence agree.

Two older teaching ideas sit underneath that demand. Bruner’s spiral asks that a powerful idea return later in a richer form, rather than being taught once and left behind (Bruner, 1960). The electron, the photon, and the nucleus do return: first as a particle in an apparatus, later as a wave, later as a medical or industrial use. Papert’s constructionism asks that the student build a public object to think with (Papert, 1980). Here the object is the running experiment: the student changes a control, watches a quantity move, and has to say which law made it move.

The science-and-engineering practices in the U.S. National Research Council framework are a practical checklist, even for a course that does not follow the Next Generation Science Standards line by line (National Research Council, 2012; NGSS Lead States, 2013). The relevant practices are developing and using models, using mathematics, planning an investigation by changing one control, analyzing data on the screen, and constructing an explanation. The laboratory is organized so that a single experiment can host several of those practices in one sitting.

International language for the same aim is scientific literacy: the ability to explain phenomena, evaluate an investigation, and interpret data (OECD, 2019). Atomic Visual AI is a tool for the first and third of those, and for a limited form of the second. The student can vary a condition. The student cannot, inside most labs, invent a wholly new apparatus. That limit is stated again in Section 8.

## 3. Atomic physics as the spine of the course

The subject matter is not a single formula. It is a sequence of models.

Students begin with experiments that establish the pieces of the atom: cathode rays, the oil drop, the mass spectrometer, scattering, and the nuclear model. They then meet light as a problem for classical physics. The Rayleigh–Jeans law, Planck’s quantization, the photoelectric effect, and the hydrogen spectrum are one argument told in several rooms. Wave and particle behavior follow: double slit, Davisson–Germer, de Broglie, Compton. Quantum structure comes next: Bohr, spin, the Schrödinger equation, the well, uncertainty, and the three-dimensional orbital. Nuclear topics, detectors, and electromagnetic machines extend the same habits of seeing and calculating into larger apparatus.

Two later groups stop the course from ending at the textbook atom. One group is applications that use atomic physics in ordinary technology: an X-ray image, magnetic resonance, a PET scan, carbon dating, a solar cell, a power plant, a smoke detector. The other is a teaching model of probabilistic safety assessment for a pressurized-water reactor. That model asks a different scientific question. It does not ask what the atom is. It asks how often a designed system fails, and which failure carries the risk. The numbers are a teaching model of a two-loop plant, not a license calculation for any real station. The educational point is the structure of the argument: initiators, safety functions, cut sets, and the difference between core damage and a large early release.

A formula handbook sits beside the experiments so that a relation can be looked up in mathematical notation after it has been seen in a picture. The notation is rendered locally. Titles of experiments stay in ordinary words, so the navigation of the course is not itself a decoding task.

## 4. The laboratory as a learning environment

The software is a Chrome page served from the same computer. A small local program delivers the files. Nothing in a lesson requires a network after the program has been installed. That choice is pedagogical as well as technical. A school can run the work in a room without reliable internet. A student can also trust that a wrong answer stays on the machine. Mastery records, assessment history, and exercise edits live in the browser’s own storage.

Each experiment has the same outer shape. A picture occupies the main view, often in two dimensions and sometimes in three. A principle card states the idea, the equation, and what to notice. Controls change one physical quantity at a time. A short reading updates with the picture. Learn opens a guide. Exercises opens problems for that experiment. The repeated shape matters. Students spend their attention on the new law, not on a new interface.

The picture is supposed to teach. Labels name parts in ordinary language. A mass spectrometer shows the source, the selector, the field, and the detector, and it shows why neon has more than one line. A fault tree says “feedwater is lost” rather than leaving the student with an unexplained code. A risk monitor says what a diesel or a turbine-driven pump does before it quotes a frequency. This is the STEAM demand in practice: the visual design is part of the explanation.

Assessment can gather problems from experiments the teacher or student selects, open them in a new browser tab, and keep a history. The clock stops when the sitting ends. The problems are selection items with a reason and a solution. They are a check, not a substitute for the experiment.

## 5. The artificial intelligence, and what it is not

The project uses the words “AI” for several different algorithms. A teacher should keep them separate. None of them is a general chat model. None of them writes an essay about physics from the open internet. That absence is a feature of the design. The student cannot paste a question into a box and receive an uncheckable paragraph.

### 5.1 A network that learns a known function

In the orbital explorer, a small neural network implemented with TensorFlow.js trains, on the student’s machine, toward the radial part of the hydrogen wavefunction. The exact quantum result is already known to the program. The educational event is the approach to that result. The student sees a fit improve and can compare it with the analytic curve. This is a STEAM moment of a particular kind: the same object is a physics solution, a numerical technology, and a picture. It is also an honest use of a network. The network is not being asked to invent the physics. It is being asked to approximate a function the course can verify.

The network runs on the CPU, with a WebAssembly backend when that is available. A classroom laptop does not need a separate graphics processor for the lesson to proceed.

### 5.2 A study finder

AI assist is a search across the experiments the student is allowed to see. The student types an aim, such as the Pauli principle or a threshold frequency. The program ranks labs by a text fit, in the BM25 family of rankings, over titles, principles, guides, and exercise prompts (Robertson and Zaragoza, 2009). Choosing a result opens that experiment.

This is retrieval, not tutoring. Its educational value is navigation in a large curriculum. A course with this many rooms needs a way to enter from an idea rather than from a menu position. The finder can fail when the student’s words do not appear in the laboratory’s own language. That failure is visible: the list is weak or empty, and the student can rephrase. A cloud chatbot would hide the same failure inside a fluent answer.

### 5.3 A step checker

For calculation problems, the student submits one algebraic step at a time. The checker compares the step with the relations stored for that problem and marks the first step that breaks them. The final number stays hidden until the student asks for it. The point is to locate the broken law, not to grade a final box. This matches the mathematics practice in STEM more closely than a right-or-wrong mark on the last line.

The checker is only as good as the stored relations. It is not a general algebra engine for any expression the student might invent. Teachers should use it on the problems that were written for it, and should still read a novel solution themselves.

### 5.4 Knowledge tracing

After an exercise, the program updates a local probability that the student knows the idea tied to that experiment. The update is a form of Bayesian knowledge tracing: a right answer raises the probability, a wrong answer lowers it, and a small chance of a lucky guess or a slip is built into the update (Corbett and Anderson, 1995). The record never leaves the browser. The sidebar can then suggest a next experiment among the ideas that still look weak.

The model is deliberately small. It treats an experiment as one idea, not as a map of every misconception. A low probability means “this idea has been shaky in recent answers,” not “this student cannot learn the topic.” Used that way, it is a memory aid for practice. Used as a judgment of a person, it would be a misuse.

### 5.5 A search agent on the open experiment

The agent lets the student name a target value and a target variable. It then moves the real controls of the current experiment, trying to reach that reading. The student can watch the tries or race them. The simulator, not the agent, decides whether a try is close. The agent is there to make the principle visible: changing this control changes that quantity, and the search is a method for hunting the value, not a substitute for knowing why the value moves.

A filter rejects targets that are only an echo of the slider itself. The lesson is about the law, not about dragging a knob until the knob’s own label matches a number.

### 5.6 AI as subject matter, not only as a tool

In the safety-assessment group, the student also studies simplified versions of tools that the nuclear industry discusses: a fast stand-in for a slow model, a control chart that notices drift, a maintenance rule based on measured wear, and a diagnosis that weighs symptoms. These screens are teaching models. They show the idea of a surrogate, an anomaly, a threshold, and a symptom table. They are not operational software for a plant. Putting them in the course matters for STEM literacy. Students should see that “AI” can mean a straight-line stand-in or a chart limit, and that each of those has a region where it stops being trustworthy.

## 6. How a lesson can use the laboratory

A single sitting maps cleanly onto the 5E pattern of engage, explore, explain, elaborate, and evaluate (Bybee et al., 2006).

1. **Engage.** The teacher opens the experiment and asks what the picture seems to be doing, before any slider moves. For the photoelectric effect, the question can be why some colors eject electrons and others do not, at the same brightness.
2. **Explore.** Students change one control. They record the reading and the direction of the change. The agent can be raced only after the student has made a prediction. Racing it first turns the law into a spectator sport.
3. **Explain.** The principle card and the formula are read against the picture. The student writes the relation in words and in symbols. The study finder can be used here if the class needs a neighboring experiment, not as a replacement for the explanation.
4. **Elaborate.** The class moves to a later room in the spiral. Photoelectric threshold becomes the photon in a detector, or the work function in a later application. A safety lesson elaborates by taking one component out of service and reading which accident path grew.
5. **Evaluate.** Exercises, the step checker, and, when the teacher wants a broader sample, the assessment tab. Knowledge tracing may suggest the next practice. The suggestion is a hint to the teacher as much as to the student.

A short written product keeps the STEAM side honest. After the sitting, the student sketches the apparatus, labels three parts, writes the equation, and writes one sentence of the form “when I increased X, Y changed because….” The sketch is not decoration. It is the test that the picture in the software became a picture in the student’s mind.

## 7. One path through the subject

The following path is an example, not a required syllabus. A teacher can enter at any room.

| Stage | Experiments | STEM work | What the student should be able to say |
| --- | --- | --- | --- |
| Pieces of the atom | Cathode ray, oil drop, mass spectrometer, Rutherford | Measure, model, calculate a radius or a charge | Matter has charged pieces; neon’s several lines are isotopes; the nucleus is small |
| Light and quanta | Rayleigh–Jeans, Planck, photoelectric effect, hydrogen spectrum, Frank–Hertz | Compare a classical prediction with a measured threshold or a line | Energy arrives in quanta; lines come from level differences |
| Waves and particles | Double slit, de Broglie, Davisson–Germer, Compton | Use \(\lambda = h/p\) on a real target | A wavelength belongs to matter as well as to light |
| Quantum structure | Bohr model, uncertainty, particle in a box, orbital explorer | Read a wavefunction as a probability, and watch a network approach the known radial solution | The orbital is a probability picture, not a track |
| Uses | X-ray image, MRI, PET, carbon dating, solar cell, smoke detector | Connect a constant or a decay law to a device | The same relations leave the classroom and enter instruments |
| Systems | Fault tree, event tree, risk monitor | Add probabilities and explain a sum | A risk number is a sum of paths; taking one pump out changes some paths more than others |

The last row is the least familiar to a general physics course, and it is worth keeping. Students who can compute a half-life still need practice reading a frequency that is built from many small frequencies. The Explain note in the risk monitor is written for that reading. It states which initiator carries the share, why a tube rupture counts fully toward an early release, and why containment sprays change the release more than they change core damage.

## 8. What the project does not claim

Several boundaries belong in any education paper about this software.

The laboratory does not replace a teacher, a laboratory bench, or a safety analysis. Oil-drop numbers on a screen are not a measurement the student made. Reactor frequencies are a teaching model. They must not be copied into a real safety document.

The local AI does not understand a free question in the way a person does. The study finder retrieves. The step checker compares. The knowledge tracer updates a probability. The agent searches. The orbital network approximates a known function. Calling all of these “AI” is fair only if the lesson also says which kind. A course that hides the mechanism teaches a magical picture of intelligence, which is a poor STEAM outcome.

No learning-gain study is reported here. The argument is about alignment: the tasks the software asks for are the tasks a STEM course should ask for. Whether a particular class learns more with it is an empirical question for that class.

Assessment items can be answered without the picture if a student memorizes the sentence. The experiment and the written “when I changed X” sentence are what protect against that. The software records practice. It does not certify competence.

## 9. Conclusion

Atomic Visual AI holds a large atomic and nuclear curriculum in one offline room. Its STEM content is the sequence from the electron and the nucleus to the quantum model, the instrument, and the engineered system. Its STEAM content is the demand that those ideas be visible: labeled apparatus, three-dimensional probability, formulas that match the picture, and diagrams that can be read aloud. Its artificial intelligence is local, narrow, and checkable. A network approaches a known wavefunction. A search opens the experiment that discusses the student’s topic. A checker marks a broken step. A small probability model remembers which idea was shaky. An agent hunts a target on the real controls. In the safety lessons, the student also studies the limits of stand-ins, alarms, and symptom tables.

That combination is a workable answer to a current school problem. Students are surrounded by fluent machine text that they cannot verify. A physics laboratory can teach a different habit. The picture, the formula, and the tool have to agree, and the student is the person who checks the agreement. STEM supplies the claim, the instrument, the design, and the equation. STEAM supplies the representation that makes the claim discussable. The AI, kept small and local, supplies practice and navigation without taking the checking away.

## References

Anderson, L. W., and Krathwohl, D. R., eds. *A Taxonomy for Learning, Teaching, and Assessing: A Revision of Bloom’s Taxonomy of Educational Objectives.* New York: Longman, 2001.

Bruner, J. S. *The Process of Education.* Cambridge, MA: Harvard University Press, 1960.

Bybee, R. W., Taylor, J. A., Gardner, A., Van Scotter, P., Carlson Powell, J., Westbrook, A., and Landes, N. *The BSCS 5E Instructional Model: Origins and Effectiveness.* Colorado Springs: BSCS, 2006.

Corbett, A. T., and Anderson, J. R. “Knowledge Tracing: Modeling the Acquisition of Procedural Knowledge.” *User Modeling and User-Adapted Interaction* 4 (1995): 253–278.

International Atomic Energy Agency. *Development and Application of Level 1 Probabilistic Safety Assessment for Nuclear Power Plants.* IAEA Safety Standards Series No. SSG-3. Vienna: IAEA, 2010.

National Research Council. *A Framework for K–12 Science Education: Practices, Crosscutting Concepts, and Core Ideas.* Washington, DC: National Academies Press, 2012.

NGSS Lead States. *Next Generation Science Standards: For States, By States.* Washington, DC: National Academies Press, 2013.

OECD. *PISA 2018 Assessment and Analytical Framework.* Paris: OECD Publishing, 2019.

Papert, S. *Mindstorms: Children, Computers, and Powerful Ideas.* New York: Basic Books, 1980.

Robertson, S., and Zaragoza, H. “The Probabilistic Relevance Framework: BM25 and Beyond.” *Foundations and Trends in Information Retrieval* 3, no. 4 (2009): 333–389.

Yakman, G. “STEAM Education: An Overview of Creating a Model of Integrative Education.” Paper presented at the Pupils’ Attitudes Towards Technology conference, Salt Lake City, 2008.

## Note on the software

The description of features in this paper follows the Atomic Visual AI project as built in this folder: the experiment groups registered in `src/modules/registry.js`, the offline shell, the orbital network, the study finder, the step checker, knowledge tracing, the laboratory agent, assessment, and the probabilistic-safety teaching labs. Where a screen simplifies an industrial method, this paper treats that simplification as a teaching choice, not as an operational tool.
