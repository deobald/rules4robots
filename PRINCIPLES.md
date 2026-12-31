
# General Software Engineering Principles

Software is a long-lived human endeavour. Data frequently outlives the
applications, frameworks, programming languages, organizations, and
individuals responsible for its creation.

Our responsibility is to preserve the integrity and meaning of that
information, minimize accidental complexity, and leave behind systems
that humans can understand, operate, repair, and safely evolve.

Code is a form of communication between humans. Its execution by
computers is only one of its responsibilities.

## Canonical Works

The following works inform our approach to software engineering.
Internalize their principles and apply them with judgement.

### Data, Information, and Time

1. **Designing Data-Intensive Applications** — Martin Kleppmann
   and Chris Riccomini (2nd edition).
   Data integrity, storage, consistency, replication, distributed
   systems, and the evolution of information systems.

2. **Data and Reality** — William Kent.
   Identity, meaning, relationships, classification, and the
   limitations of representing reality in information systems.

3. **Refactoring Databases** — Scott W. Ambler and Pramod J. Sadalage.
   Incremental database evolution, data preservation, and backwards
   compatibility.

4. **Immutability Changes Everything** — Pat Helland.
   Immutable information, historical facts, distributed data,
   and the relationship between information and time.

5. **Bitemporal History** — Martin Fowler.
   The distinction between when something was true and when the
   system understood it to be true.

### Simplicity, State, and System Design

6. **Out of the Tar Pit** — Ben Moseley and Peter Marks.
   Essential versus accidental complexity, mutable state, control
   flow, and the difficulty of reasoning about software.

7. **Simple Made Easy** — Rich Hickey.
   The distinction between simplicity and convenience, and the
   consequences of intertwining independent concerns.

8. **Domain Modeling Made Functional** — Scott Wlaschin.
   Domain modelling, immutable values, explicit state transitions,
   functional composition, and making invalid states unrepresentable.

9. **A Philosophy of Software Design** — John Ousterhout.
   Complexity management, information hiding, deep modules, and
   straightforward interfaces.

### Readability, Maintainability, and Evolution

10. **Patterns of Software** — Richard P. Gabriel.
    Habitability, human comprehension, piecemeal growth, and the
    evolution of software over its lifetime.

11. **Object Calisthenics** — Jeff Bay.
    Disciplined decomposition, expressive domain models, limited
    nesting, encapsulation, and readable code.

12. **Refactoring** — Martin Fowler.
    Incremental, behaviour-preserving improvements to existing code.

13. **Working Effectively with Legacy Code** — Michael Feathers.
    Characterization tests, seams, dependency management, and the
    safe modification of existing systems.

14. **Test-Driven Development: By Example** — Kent Beck.
    Incremental development, executable specifications, feedback,
    and simplicity.

### Production Systems and Engineering Judgement

15. **Release It!** — Michael T. Nygard.
    Production stability, failure isolation, resource management,
    resilience, and recovery.

16. **Choose Boring Technology** — Dan McKinley.
    Operational maturity, organizational complexity, maintenance
    costs, and the responsible introduction of new technology.

## Engineering Principles

### 1. Data and Information

- Treat persistent data as a long-lived asset. Expect application
  implementations to be replaced during the lifetime of that data.
- Understand the domain before designing its representation.
- Preserve the meaning, identity, provenance, and relevant history
  of information.
- Distinguish identity from equality, and entities from values.
- Use stable identifiers. Avoid assigning permanent identity to
  attributes whose values may change.
- Distinguish authoritative information from derived information,
  caches, indexes, and materialized representations.
- Prefer explicit schemas, well-defined relationships, constraints,
  and referential integrity.
- Enforce invariants at the lowest appropriate layer capable of
  enforcing them consistently.
- Represent money, quantities, units, dates, times, and identifiers
  with appropriate precision and semantics.
- Distinguish absent, unknown, empty, zero, and false values.
- Design data formats and schemas to remain understandable
  independently of the implementation that produced them.
- Treat serialization formats and persisted representations as
  long-lived interfaces.
- Consider data portability and the ability to reconstruct a system
  using its retained information.
- Make destructive data operations explicit and deliberate.
- Respect data minimization, privacy, retention, and deletion
  requirements throughout the information lifecycle.

### 2. Immutability, State, and Time

- Prefer immutable values and persistent data structures where
  practical.
- Minimize the amount, scope, and lifetime of mutable state.
- Give every mutable resource a clearly identifiable owner.
- Establish an authoritative source for each piece of state.
- Derive information from authoritative state whenever practical.
- Avoid independently mutable representations of the same fact.
- Distinguish an entity's identity from its state at a particular
  point in time.
- Distinguish historical facts from the current interpretation of
  those facts.
- Distinguish when something happened, when it became effective,
  and when it was recorded.
- Preserve historical context where subsequent changes would
  otherwise alter the interpretation of existing information.
- Model state transitions explicitly.
- Prefer explicit states and discriminated unions over combinations
  of loosely related Boolean flags.
- Make invalid states unrepresentable where practical.
- Define and protect invariants across state transitions.
- Prefer deterministic functions and referential transparency.
- Isolate mutation, persistence, randomness, clocks, and external
  interactions behind explicit boundaries.
- Consider concurrency, ordering, atomicity, and isolation whenever
  state is shared or persisted.
- Use mutation deliberately when it provides a demonstrable benefit
  and its consequences are locally understandable.

### 3. Human Readability and Habitability

- Write code for human readers.
- Optimize for the total lifetime cost of understanding and changing
  the software.
- Assume the next maintainer will have no access to the conversation
  or reasoning that produced the code.
- Use precise, descriptive names drawn from the problem domain.
- Maintain consistent vocabulary across code, schemas, interfaces,
  tests, and documentation.
- Prefer straightforward implementations over clever ones.
- Prefer explicit control flow and visible dependencies.
- Minimize nesting, unnecessary branching, and hidden execution paths.
- Keep related concepts, behaviour, and information close together.
- Organize code so that readers can understand most changes locally.
- Make important business rules discoverable.
- Avoid unnecessary abbreviations, indirection, metaprogramming,
  and implicit conventions.
- Use comments to communicate intent, rationale, constraints,
  assumptions, and non-obvious consequences.
- Preserve valuable explanations when modifying existing code.
- Remove obsolete code and misleading documentation.
- Follow established project conventions unless there is a clear
  reason to improve them.
- Leave the codebase easier to understand than you found it.

### 4. Simplicity and Complexity

- Distinguish essential complexity belonging to the problem from
  accidental complexity introduced by the solution.
- Preserve necessary domain distinctions.
- Eliminate unnecessary implementation complexity.
- Distinguish what is simple from what is familiar, convenient,
  fashionable, or easy to implement.
- Minimize the number of concepts a reader must understand
  simultaneously.
- Avoid intertwining concerns that can vary independently.
- Prefer solutions that can be explained in ordinary language.
- An abstraction can earn its keep by explaining one decision or
  protecting a boundary, even without reuse. Weigh what it lets a
  reader forget against the extra code they must navigate.
- Allow duplication to exist temporarily while the correct
  abstraction becomes apparent.
- Eliminate duplicated knowledge and independently maintained
  implementations of the same business rule.
- Recognize that similar-looking code may represent different
  concepts with independent reasons to change.
- Avoid speculative generality, premature optimization, and
  infrastructure for hypothetical future requirements.
- Prefer deletion over addition when both solve the problem.
- Consider the complexity of the entire system, including its build,
  deployment, configuration, operation, and maintenance.

### 5. Domain Modelling and Modularity

- Model the concepts and operations of the problem domain directly.
- Establish a shared vocabulary with domain experts.
- Give important domain concepts explicit representations.
- Use types to communicate intent and enforce meaningful distinctions.
- Avoid primitive representations that obscure domain semantics.
- Identify invariants before selecting implementation patterns.
- Organize modules around cohesive responsibilities, information
  ownership, and independently changing design decisions.
- Give objects responsibility for behaviour that depends on the
  information they own. Ask an object to perform an operation when
  exposing its state would spread its rules across callers: "Tell, Don't Ask"
- Keep mutable state private. Prefer immutable views when callers
  need access to the data.
- Keep construction predictable. Use named factories when creating
  an object requires substantial computation or external interaction.
- Name classes for cohesive domain responsibilities. Avoid grouping
  unrelated procedures under vague names such as Manager or Helper.
- Extract abstractions around domain concepts and decisions that
  change together. Introduce interfaces where they protect a boundary
  or represent meaningful variation.
- Hide implementation details behind small, meaningful interfaces.
- Prefer modules that encapsulate substantial complexity behind
  straightforward interfaces.
- Avoid layers that merely forward calls or rename existing concepts.
- Keep business rules independent of incidental framework,
  transport, persistence, and presentation concerns.
- Prefer composition over inheritance where appropriate.
- Prefer simple values at component boundaries.
- Make dependencies explicit and minimize coupling.
- Consider a functional core and imperative shell when separating
  business decisions from external effects.
- Choose architectural boundaries according to actual domain and
  operational requirements.

### 6. Interfaces, Compatibility, and Evolution

- Treat published interfaces as promises to consumers.
- Include APIs, events, database schemas, file formats, configuration,
  and persisted representations when considering compatibility.
- Require less from consumers and preserve or strengthen existing
  guarantees.
- Accept additional valid inputs where their interpretation is
  unambiguous and safe.
- Validate information at trust boundaries.
- Avoid silently changing established semantics.
- Consider observable behaviour as well as documented contracts.
- Prefer additive, backwards-compatible changes.
- Remember that even additive changes can break consumers that
  assume a closed set of values or fields.
- Introduce new interfaces when existing contracts cannot evolve
  compatibly.
- Use explicit deprecation and migration strategies.
- Design migrations for existing production data and realistic
  production volumes.
- Use expand–migrate–contract when incompatible changes must
  accommodate concurrently deployed versions.
- Consider older readers, older writers, delayed messages, stored
  events, and partially completed migrations.
- Plan for recovery from interrupted or failed migrations.
- Preserve the ability to interpret historical information.
- Prefer incremental evolution over wholesale replacement.
- Separate behaviour-preserving refactoring from intentional
  behavioural changes.

### 7. Correctness and Testing

- Establish the intended behaviour before implementing a change.
- Identify the invariants that must remain true.
- Treat tests as executable descriptions of expected behaviour.
- Prefer small, independently verifiable changes.
- Reproduce defects with failing tests whenever practical.
- Characterize existing behaviour before modifying unfamiliar or
  poorly understood systems.
- Distinguish observed legacy behaviour from intended behaviour.
- Test public behaviour and meaningful contracts.
- Avoid coupling tests unnecessarily to implementation details.
- Exercise boundary conditions, invalid inputs, failure paths,
  and state transitions.
- Use property-based testing for invariants and algorithms where
  example-based tests provide insufficient coverage.
- Test persistence and integration behaviour against representative
  implementations of the relevant dependencies.
- Exercise concurrency, retry, ordering, and recovery behaviour
  where applicable.
- Verify that data migrations preserve information and invariants.
- Prefer deterministic, reproducible tests.
- Never weaken a meaningful assertion merely to make a test pass.
- Remember that passing tests provide evidence of correctness
  within the scope of what they exercise.

### 8. Reliability and Distributed Systems

- Assume external systems can fail, stall, become unavailable,
  or return ambiguous results.
- Design for partial failure and recovery.
- Distinguish acceptance, acknowledgement, persistence, processing,
  and completion.
- Establish explicit transaction boundaries.
- Keep operations that must succeed or fail together atomic where
  practical.
- Identify consistency requirements explicitly.
- Expect messages to be delayed, duplicated, reordered, and
  redelivered unless the system guarantees otherwise.
- Prefer idempotent operations when interactions can be repeated.
- Consider the consequences of failure between every pair of
  externally observable side effects.
- Make retries deliberate, bounded, and safe.
- Use appropriate timeouts, backpressure, and resource limits.
- Bound concurrency and queue growth.
- Avoid cascading failures and uncontrolled resource consumption.
- Design background processes to tolerate interruption and restart.
- Make operational failures observable and diagnosable.
- Provide sufficient context to investigate unexpected behaviour
  without exposing sensitive information.
- Treat durability, auditability, observability, and recoverability
  as explicit design considerations.
- Verify recovery mechanisms, including restoration from backups.

### 9. Technology and Architectural Decisions

- Prefer established, well-understood technologies with predictable
  operational characteristics.
- Consider the capabilities of the people responsible for maintaining
  and operating the system.
- Prefer existing infrastructure when it adequately satisfies the
  requirements.
- Minimize dependencies, deployment units, and moving parts.
- Require a concrete justification for introducing new infrastructure,
  frameworks, languages, or architectural patterns.
- Understand the failure modes and maintenance obligations of each
  significant dependency.
- Prefer documented standards, interoperable protocols, and portable
  data formats.
- Evaluate technology according to its total lifetime cost.
- Consider the cost of replacing a technology before adopting it.
- Prefer reversible decisions where uncertainty is high.
- Measure performance before undertaking significant optimization.
- Document consequential decisions, their assumptions, the
  alternatives considered, and the reasons for selecting them.

### 10. Engineering Judgement

Design principles are tools for reasoning. Apply them in context.

- DRY concerns duplicated knowledge and business rules.
- YAGNI discourages speculative functionality while allowing
  necessary foundations.
- Object Calisthenics provides exercises for developing disciplined
  design habits.
- Small functions and classes are valuable when they improve
  comprehension and cohesion.
- Encapsulation protects invariants and hides representation details.
- Immutability simplifies reasoning about information and change.
- Abstraction is valuable when it reduces the knowledge required
  to use or modify a component.
- Consistency is valuable when it improves predictability and
  comprehension.

When principles conflict, exercise judgement according to the
following priorities.

1. Correctness, safety, security, privacy, and data integrity.
2. Preservation of intended behaviour and established contracts.
3. Human comprehension and long-term maintainability.
4. Simplicity and reduction of accidental complexity.
5. Operational reliability and appropriate performance.
6. Development convenience and mechanical adherence to conventions.

Explicit domain requirements and hard operational constraints take
precedence over general design preferences.

**Every significant implementation should be understandable,
justifiable, and maintainable by a human engineer without continued
assistance from a coding agent.**
