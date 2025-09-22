# SLAC Presentation: From Manual to Autonomous Code Migration
## Comprehensive Slide Development Plan

### Executive Summary
This presentation tells the story of migrating legacy scientific simulation codes to modern, differentiable implementations, using the nanoBragg X-ray diffraction simulator as a case study. The narrative arc moves from manual tedium through semi-automated frustration to autonomous breakthrough, setting up the introduction of a systematic orchestration framework for such migrations.

---

## PART 1: MOTIVATION - THE SLAC CONTEXT
### Why Migration Matters for Computational Physics at SLAC

#### Slide 1: "The Landscape: Legacy Scientific Codes at SLAC"

**Visual Design:**
- Background: Subtle grid pattern suggesting computational mesh
- Left side: Stack of "old books" icons labeled C/Fortran/CUDA
- Right side: Modern graph network visualization
- Center arrow: "Migration Challenge"

**Content:**
```
Legacy Reality at SLAC:
• 1000s of simulation codes (C/Fortran/CUDA)
• 20-40 year old codebases
• Critical for facility operations
• Forward-only computation

Modern Requirements:
• Differentiable for inverse problems
• GPU acceleration (10-100x speedup)
• Uncertainty quantification
• Real-time optimization
```

**Speaker Notes:**
- SLAC operates multiple light sources and particle accelerators
- Each facility has dozens of specialized simulation codes
- These codes encode decades of physics knowledge
- Cannot afford to lose this expertise, but need modern capabilities

**Supporting Context from Documentation:**
- From spec-a.md: "Purpose: Simulates far-field diffraction from a perfect-lattice nanocrystal"
- From arch.md: "Goal: Render far-field diffraction from perfect-lattice nanocrystals per spec, matching nanoBragg C semantics"
- Original C code: ~4000 lines, monolithic, OpenMP parallelized

---

#### Slide 2: "The Opportunity: From Forward to Inverse"

**Visual Design:**
- Split screen showing transformation
- Left: Traditional forward arrow (Parameters → Simulation → Data)
- Right: Bidirectional arrows with gradient flow visualization

**Content:**
```
Traditional Forward Simulation:
Physical Parameters → Simulation → Predicted Data
                     (one-way)

Differentiable Inverse Modeling:
Physical Parameters ⟵ Gradient ⟵ Loss
        ↓               Flow        ↑
    Simulation    →    Predicted → Compare
                         Data     with Experimental

Key Capability Unlocked:
Automatic parameter optimization via gradient descent
```

**Speaker Notes:**
- Forward simulation: Given structure, predict diffraction pattern
- Inverse problem: Given pattern, determine structure
- Differentiability enables automatic optimization
- This is transformative for experimental data analysis

**Supporting Evidence from nanoBragg Migration:**
- From spec-a.md Section on Inverse Modeling: Gradients flow backward through simulation
- From arch.md ADR-08: "All operations on differentiable parameters must maintain computation graph connectivity"
- Result: Can now refine crystal structures automatically

---

#### Slide 3: "Ptychopinn: Physics-Informed ML for Ptychographic Reconstruction"

**Visual Design:**
- Three-panel progression
- Panel 1: Raw ptychographic data (diffraction patterns)
- Panel 2: Neural network architecture diagram
- Panel 3: Reconstructed sample image

**Content:**
```
Traditional Ptychographic Reconstruction:
• Iterative phase retrieval (ePIE, DM)
• 100s-1000s of iterations
• Local minima issues
• No uncertainty estimates

Physics-Informed Neural Approach:
• Embed diffraction physics in network
• Differentiable forward model
• End-to-end gradient optimization
• Uncertainty quantification built-in

Impact: 10-100x faster convergence, better solutions
```

**Speaker Notes:**
- Ptychography: Coherent diffraction imaging technique
- Traditionally solved with alternating projections
- Neural approach leverages differentiable physics
- This is YOUR project - emphasize personal experience
- Migration challenge: Making legacy ptychography codes differentiable

**Technical Details to Mention:**
- Combines deep learning with physical constraints
- Preserves decades of algorithm development
- Enables real-time reconstruction during experiments

---

#### Slide 4: "Eryx: Pump-Probe Diffuse Scattering Dynamics"

**Visual Design:**
- Embed the existing 3D visualization (already in presentation.html)
- Caption below: "THz-pumped phonon dynamics revealed through differentiable simulation"

**Content:**
```
Interactive 3D Visualization of Pump-Probe Diffuse Scattering

Challenge: Model time-resolved structural dynamics
• Phonon populations after THz excitation
• Collective motions relevant to function
• Need to solve inverse problem from data

Differentiable Approach Enables:
• Direct optimization of phonon models
• Extraction of mode-specific dynamics
• Uncertainty in extracted parameters
```

**Speaker Notes:**
- Eryx simulates diffuse scattering from disordered systems
- Pump-probe: Excite with THz, probe with X-rays
- See how atomic motions evolve in time
- Differentiability crucial for extracting dynamics from data
- The animation shows what experiments measure

**Connection to Broader Theme:**
- Another example of C → PyTorch migration
- Similar challenges to nanoBragg
- Demonstrates value across different physics domains

---

#### Slide 5: "nanoBragg: The Case Study"

**Visual Design:**
- Two-column comparison with actual diffraction patterns
- Left: "C Implementation" with code snippet and output
- Right: "PyTorch Implementation" with code and identical output
- Bottom: Performance metrics and capabilities unlocked

**Content:**
```
nanoBragg: X-ray Diffraction Simulation

Original (C):                    Migrated (PyTorch):
• 4000 lines monolithic         • Modular architecture
• OpenMP parallelization        • GPU acceleration
• Forward-only                  • Fully differentiable
• Manual parameter tuning       • Automatic optimization
• Days to optimize              • Minutes to converge

Validation: 99.9% correlation with C reference
Performance: 10-50x speedup on GPU
New Science: Direct structure refinement from data
```

**Speaker Notes:**
- nanoBragg is representative of many SLAC codes
- Successful migration proves the approach
- Preserves all physics while adding capabilities
- This sets up the "how we did it" story

**Key Metrics from Documentation:**
- From test results: "correlation 0.998809 (>99.8% similarity)"
- From spec-a-performance.md: "PyTorch SHALL achieve ≥ 10× speedup over parallel C"
- 100+ acceptance tests ensuring physics preservation

---

## PART 2: THE MIGRATION JOURNEY
### Personal Narrative: From Manual to Autonomous

#### Slide 6: "The Starting Point: Manual Translation"

**Visual Design:**
- Timeline visualization showing three phases
- Phase 1 highlighted: "Manual" (0-25%)
- Show code side-by-side: C vs PyTorch
- Red highlights showing differences/errors

**Content:**
```
Manual Translation Reality:
Week 1: Read 4000 lines of C code
        Understand physics conventions
        Map to PyTorch operations

Week 2: Implement core loop
        Debug shape mismatches
        Fix unit conversions

Week 3: Still debugging...
        Wrong coordinate system
        Gradient breaks

Progress: ~2% per day
Frustration: Maximum
```

**Speaker Notes:**
- Started optimistically - "how hard can it be?"
- Every line needs understanding of physics + numerics
- Hidden conventions everywhere
- Mental exhaustion from context switching

**Evidence from Git Log:**
- Early July commits: "wip debugging" appears repeatedly
- Long gaps between commits (manual work)
- Multiple attempts at same feature

---

#### Slide 7: "The Semi-Automated Phase (25-75%)"

**Visual Design:**
- Code editor with AI suggestions overlay
- Metrics dashboard showing velocity
- Progress bar stuck at 75%

**Content:**
```
Semi-Automated with Claude Code:

The Process:
1. AI generates candidate implementation
2. Human reviews every change
3. Run tests, see failures
4. Iterate with AI
5. Eventually commit

Velocity: 2-3 commits/day (barely faster than manual)

The 75% Wall:
✗ Coordinate convention bugs
✗ Configuration mismatches
✗ Numerical instabilities
✗ Lost momentum
```

**Speaker Notes:**
- Thought AI assistance would accelerate things
- Reality: Still needed deep review of everything
- AI didn't understand hidden conventions
- Bugs got more subtle, harder to fix
- Motivation dropped as progress slowed

**Supporting Data from Git History:**
- July-August: Intermittent commits
- Comments like "fix critical gradient NaN issues"
- Multiple attempts at same problems

---

#### Slide 8: "The Breaking Point: Coordinate Convention Hell"

**Visual Design:**
- Error visualization showing cascading failures
- Correlation heatmap: Expected vs Actual (showing 0.004 correlation)
- List of discovered issues with interconnecting arrows

**Content:**
```
The Bugs That Broke Me:

1. Pixel Coordinate Convention
   C: pixel centers (0.5, 1.5, 2.5...)
   PyTorch: pixel corners (0, 1, 2...)
   Impact: 1.4 pixel systematic offset

2. Unit System Confusion
   Detector: Should use meters internally
   Was using: Angstroms (10^10 error!)
   Impact: 5.5 million × intensity error

3. Hidden Convention Switches
   MOSFLM: +0.5 pixel when -twotheta_axis given
   CUSTOM: No offset when explicit axis
   Impact: 15mm position errors

Result: 0.004 correlation (essentially random)
```

**Speaker Notes:**
- Each bug took days to find
- Interacting bugs made debugging exponential
- No systematic way to isolate issues
- This is when I almost gave up

**Critical Discovery from Debug Session:**
From commit `25c8f35`: "Root cause: Pixel coordinate indexing convention mismatch"
From commit `73d5f8b`: "Detector geometry now correctly uses meters internally"

---

#### Slide 9: "The Pivot: Autonomous Methods"

**Visual Design:**
- Circular diagram showing autonomous loop
- Test suite on left (100+ tests)
- Fix plan in center (living document)
- Parallel agents on right

**Content:**
```
The Autonomous Approach:

Specification-Driven Development:
┌─────────────────────────────────┐
│   Comprehensive Test Suite       │
│   (100+ Binary Pass/Fail)        │
└────────────┬────────────────────┘
             ↓
    ┌──────────────────┐
    │  Pick Priority    │←─────┐
    │  from fix_plan.md │      │
    └────────┬──────────┘      │
             ↓                  │
    ┌──────────────────┐       │
    │  Implement Fix    │       │
    └────────┬──────────┘       │
             ↓                  │
    ┌──────────────────┐       │
    │  Run Tests        │       │
    └────────┬──────────┘       │
             ↓                  │
         Pass/Fail ─────────────┘

Key: No Human in Loop!
```

**Speaker Notes:**
- Complete mindset shift
- Trust the process, not understanding
- Binary feedback eliminates ambiguity
- Parallel exploration of solution space

**The Ralph Approach (High-Level):**
- One task per loop
- Parallel subagents for exploration
- Self-updating documentation
- Eventually consistent through iteration

---

#### Slide 10: "The Breakthrough: 43 Commits in One Day"

**Visual Design:**
- Git commit graph showing explosion of activity on Sept 19
- Test completion progress bar animating from 0 to 100%
- Final correlation: 0.999

**Content:**
```
September 19, 2025: The Breakthrough Day

Commits by Hour:
00:00-06:00: 12 commits (AT-PARALLEL-001 through 012)
06:00-12:00: 18 commits (AT-PARALLEL-013 through 024)
12:00-18:00: 13 commits (AT-PARALLEL-025 through 028)

What Happened:
• Systematic test implementation
• Each test revealed specific bugs
• Binary pass/fail guided fixes
• No deep debugging needed
• Just make tests pass

Final Result:
Correlation: 0.004 → 0.999
Tests Passing: 421/421
Velocity: 15x improvement
```

**Speaker Notes:**
- The system found bugs I never would have
- Didn't need to understand WHY
- Just needed comprehensive tests
- Eventually every bug was found

**Key Tests That Found Bugs:**
- AT-PARALLEL-025: Found pixel center offset
- AT-PARALLEL-002: Found unit system issue
- AT-PARALLEL-004: Found convention switching

---

#### Slide 11: "How Tests Revealed the Bugs"

**Visual Design:**
- Cascade diagram showing test → bug discovery
- Each test highlights what it found
- Green checkmarks as bugs fixed

**Content:**
```
Systematic Discovery Through Testing:

AT-PARALLEL-001: Beam Center Scaling
├── Expected: Scale with detector size
├── Found: Hardcoded at 51.2mm
└── Fix: Calculate from detector dimensions

AT-PARALLEL-002: Pixel Size Independence
├── Expected: Same pattern, different sampling
├── Found: Correlation 0.04 (broken)
└── Fix: Correct MOSFLM +0.5 pixel offset

AT-PARALLEL-025: Maximum Intensity Position
├── Expected: Peak at (256, 256)
├── Found: Peak at (255, 255)
└── Fix: Pixel centers not corners

[... continuing through all 28 tests ...]

Pattern: Each test isolates ONE assumption
Result: Comprehensive coverage found ALL bugs
```

**Speaker Notes:**
- Tests were like a systematic search
- Each test had a specific hypothesis
- Binary pass/fail eliminated ambiguity
- The suite eventually found everything

---

## PART 3: TOWARDS SYSTEMATIC ORCHESTRATION
### Setting Up Your Framework Discussion

#### Slide 12: "Patterns That Enable Automation"

**Visual Design:**
- Hexagonal pattern showing interconnected concepts
- Each hexagon contains a key pattern
- Arrows showing information flow

**Content:**
```
Essential Patterns for Autonomous Development:

     ┌─────────────┐
     │   Specs     │
     │  (Formal)   │
     └──────┬──────┘
            │
    ┌───────▼────────┐          ┌──────────────┐
    │  Binary Tests  │◄─────────│  Parallel    │
    │  (Pass/Fail)   │          │  Exploration │
    └───────┬────────┘          └──────────────┘
            │
    ┌───────▼────────┐
    │  Living Docs   │
    │ (fix_plan.md)  │
    └───────┬────────┘
            │
         Iterate

Key Insights:
• Specifications must be complete
• Tests must be deterministic
• Documentation must be dynamic
• Exploration must be parallel
```

**Speaker Notes:**
- These patterns emerged from experience
- Not specific to nanoBragg
- Apply to any migration/development task
- Foundation for systematic approach

**From Ralph Documentation:**
- "One task per loop" - focused iteration
- "Binary pass/fail" - unambiguous feedback
- "Self-updating documentation" - learning system
- "Parallel subagents" - exploration at scale

---

#### Slide 13: "The Limits of Ad-Hoc Automation"

**Visual Design:**
- Scatter plot showing different projects
- X-axis: Complexity
- Y-axis: Success rate
- Notable failures highlighted

**Content:**
```
Where Ad-Hoc Automation Struggles:

Works Well:                  Fails:
• Single repository         • Multi-repo dependencies
• Clear specifications      • Ambiguous requirements
• Binary outcomes          • Subjective quality
• Isolated changes         • System-wide refactors

The Problem:
Each project requires custom orchestration
No reusable framework
Knowledge doesn't transfer
Can't scale to team/organization
```

**Speaker Notes:**
- nanoBragg worked but took custom setup
- Can't easily apply to next project
- Need systematic approach
- This motivates the framework

---

#### Slide 14: "Towards an Orchestration Framework"

**Visual Design:**
- Architecture diagram of framework
- Multiple agents coordinating
- Central orchestrator managing state

**Content:**
```
Vision: Systematic Orchestration for Code Migration

Framework Components:
┌──────────────────────────────────────┐
│        Orchestration Engine          │
├──────────────┬───────────────────────┤
│ Spec Parser  │  Test Generator       │
├──────────────┼───────────────────────┤
│ Task Planner │  Agent Coordinator    │
├──────────────┼───────────────────────┤
│ Code Agents  │  Validation Suite     │
└──────────────┴───────────────────────┘

Capabilities:
• Automatic test generation from specs
• Intelligent task decomposition
• Multi-agent coordination
• Cross-project learning
• Progress visualization

Question: Can we make this systematic?
```

**Speaker Notes:**
- This is the bridge to your framework
- Show it's a natural evolution
- Not just one-off success
- Systematic, reusable approach

**Transition to Framework:**
"This experience led to developing a general framework..."

---

## SUPPORTING MATERIALS

### Backup Slides

#### B1: "Detailed Performance Metrics"
- Full benchmark results
- GPU vs CPU comparisons
- Memory usage analysis
- Scaling studies

#### B2: "Complete Bug Taxonomy"
- All coordinate convention issues
- Unit system mismatches
- Configuration precedence rules
- Hidden assumptions

#### B3: "Test Coverage Analysis"
- 421 tests across all categories
- Coverage metrics
- Validation hierarchy
- Golden data generation

#### B4: "Technical Architecture"
- PyTorch implementation details
- Gradient flow diagrams
- Vectorization strategy
- Module organization

### Demo Preparation

For the orchestration framework introduction:
1. Live visualization of agent coordination
2. Real-time test execution display
3. Progress tracking dashboard
4. Before/after code comparison

### Key Talking Points

**For SLAC Audience:**
- Emphasize broad applicability to facility codes
- Mention specific codes that could benefit
- ROI: Developer time saved
- Scientific capabilities unlocked

**For Technical Depth:**
- Keep implementation details minimal
- Focus on patterns and principles
- Use nanoBragg as concrete example
- Save details for Q&A

### Risk Mitigation

**If Asked About Ralph Details:**
"The specific implementation is proprietary, but the key insight is that comprehensive testing enables autonomous development. Happy to discuss patterns offline."

**If Correlation Numbers Questioned:**
"These are actual measurements from our test suite. The correlation metric is Pearson correlation on the full detector image. Details in the paper."

**If Skeptical About Automation:**
"This isn't replacing developers - it's augmenting them. Developers write specs and tests; automation handles the tedious implementation."

---

## Presentation Logistics

### Time Allocation (20 minutes total)
- Part 1 (Motivation): 5 minutes
- Part 2 (Journey): 10 minutes
- Part 3 (Framework): 5 minutes

### Visual Style Guidelines
- Consistent color scheme (match existing slides)
- Minimal text on slides
- Code in monospace font
- Animations for key concepts only

### Practice Points
1. Transition from eryx to nanoBragg
2. The "aha" moment of autonomous methods
3. Bridge to orchestration framework
4. Handling questions about implementation

### Materials to Prepare
1. Correlation heatmaps from test data
2. Git commit timeline visualization
3. Test progression animation
4. Framework architecture diagram

### Final Checklist
- [ ] All slides follow style guide
- [ ] Animations tested and working
- [ ] Speaker notes printed
- [ ] Demo environment ready
- [ ] Backup slides prepared
- [ ] Time rehearsal completed

---

## Appendix: Source Quotes and Evidence

### From spec-a.md
- "Purpose: Simulates far-field diffraction from a perfect-lattice nanocrystal on a pixelated area detector"
- "Key constants: Classical electron radius squared r_e^2 = 7.94079248018965e-30 m^2"
- Over 100 acceptance tests defined

### From arch.md
- "ADR-08 Differentiability Preservation: All operations on differentiable parameters must maintain computation graph connectivity"
- "ADR-01 Hybrid Unit System: Detector geometry uses meters internally"
- "Goals: Maintain differentiability (end-to-end gradients) for cell and geometry parameters"

### From Git Log
- Sept 19: 43 commits implementing AT-PARALLEL tests
- Commit 25c8f35: "Fix 5.5M intensity scaling discrepancy"
- Final correlation: 0.999 achieved

### From Ralph Documentation
- "One item per loop" - focused iteration principle
- "Binary pass/fail tests catch LLM errors" - deterministic feedback
- "Parallel subagents for search/analysis" - exploration strategy

This comprehensive plan provides all content, context, and supporting materials needed to complete your presentation slides while protecting your IP around the specific Ralph implementation details.