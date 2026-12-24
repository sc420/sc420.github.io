+++
title = "Interactive computational graph"
date = 2024-04-07
updated = 2026-12-23
+++

This is the journey of how I built an interactive web tool to wire up computational graphs and watch backpropagation and the chain rule flow through them step by step.

- **Online Demo:** <https://sc420.github.io/interactive-computational-graph/>
- **GitHub:** <https://github.com/sc420/interactive-computational-graph>

Classic calculus example, `df/dx` of `sin(x) / x`:

![Derivative of sin(x) / x in Interactive Computational Graph](https://github.com/sc420/interactive-computational-graph/raw/main/screenshots/screenshot1.png)

A 2-input, 1-output fully connected neural network with no hidden layer:

![2-input 1-output fully connected neural network](https://github.com/sc420/interactive-computational-graph/raw/main/screenshots/screenshot2.png)

---

## Why I built this

Back when I was learning machine learning, the hardest part to wrap my head around was **backpropagation**, specifically how a neural network actually trains itself using math.

We always see neural networks drawn like this:

![Colored neural network diagram](Colored_neural_network.svg)
_Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Colored_neural_network.svg)_

In reality, each neuron (circle) hides basic math operations like a weighted sum and an activation function:

![Inside a single neuron showing sum and activation function](VqOpE-1c4xc4y.jpg)
_Source: [Neural Networks and Machine Learning](https://blogs.cornell.edu/info2040/2015/09/08/neural-networks-and-machine-learning/)_

Put all of that together and your brain ties itself in knots. How does the chain rule actually flow through something this messy? Even if you get the basics, it is hard to really trust how it works in practice, and when I did not need it for work, I just skimmed tutorials and moved on.

![Step by step backpropagation math](nn-calculation.png)
_Source: [A Step by Step Backpropagation Example](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/)_

Once I finally decided to understand backpropagation properly, I noticed a lot of tutorials use **computational graphs** to break everything down into basic math nodes. Then I found this wonderful post [Calculus on Computational Graphs: Backpropagation](https://colah.github.io/posts/2015-08-Backprop/), which explained the chain rule so cleanly that it clicked immediately. That gave me the idea: why not build a web app where anyone can wire up their own graph and see the chain rule flow live?

---

## Lessons from a failed first attempt

A year before this project, I actually tried building a similar side project called `explain-derivatives`, inspired by TensorFlow's [Neural Network Playground](https://playground.tensorflow.org/).

It used Cytoscape.js and TypeScript to build arbitrary fully connected neural networks and walk through training step by step with math explanations:

![Previous failed project explain-derivatives screenshot 1](2024-04-07_16.18.36_React_App_-_Google_Chrome.png)

![Previous failed project explain-derivatives screenshot 2](2024-04-07_16.18.05_React_App_-_Google_Chrome.png)

The problem was zero upfront planning. I kept bolting on whatever feature popped into my head, which forced constant architecture rewrites until the codebase got too tangled and I gave up.

After joining a new company, reading _Clean Architecture_, and building a web app with other folks on Discord, I decided to treat this second attempt like a real software project from day one.

---

## Treating a solo side project like a real team project

To avoid repeating the same mess, I started by writing actual specs in the [`specs/`](https://github.com/sc420/interactive-computational-graph/tree/main/specs) folder and mocking up prototypes in Figma before coding:

![Figma UI prototypes](figma-prototype.png)

Even though I was the only person working on it, I pretended this was a real company project and wore different team hats. I split the work into small GitHub issues and grouped them into milestones like mini sprints.

That paid off fast. Early on when the codebase was tiny, everything felt easy. By mid-project, once the core was done and UI work piled up, the codebase suddenly felt huge. Leave it alone for a week and it honestly felt like someone else wrote it. Having focused GitHub issues kept me from getting lost when adding new features and made progress feel tangible.

---

## Clean Architecture

I structured the codebase around Uncle Bob's [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html), split into three layers:

![Clean Architecture layers for Interactive Computational Graph](clean_architecture_interactive_computational_graph.png)

- **Core (`*.ts`, pure TypeScript):** The math engine, including derivative calculation and explanations. Zero UI knowledge.
- **ReactFlow & Features:** Adapters and use-case features that depend on Core, including the [ReactFlow](https://reactflow.dev/) integration.
- **Components (React):** Pure UI pieces that never talk to Core directly.

Two things I really liked about this setup:

1. **De-risk early.** Building the Core algorithm first meant once it worked, the project was already halfway guaranteed to succeed. Everything on top was just exposing it through a UI.
2. **Swappable outer layers.** If ReactFlow ever goes unmaintained, or if I decide to ditch React someday, I can swap them out without touching the Core math.

### Plugin system for custom operations

From the start, I wanted users to be able to edit or add their own differentiable operators. That meant designing Core so `Operation` is completely decoupled from `Graph` and `GraphNode`. When `Graph` computes a node's derivative, it has no idea how that `Operation` works internally.

![Plugin architecture separating Graph from Operation](plugin-architecture.png)
_Source: [GitHub issue #4](https://github.com/sc420/interactive-computational-graph/issues/4)_

In Clean Architecture terms, `Graph` and `GraphNode` sit at the very center of Core, while `Operation` sits one ring outside them. Letting `Graph` know about `Operation` looks harmless at first, but as you keep shipping features, it is way too easy to accidentally couple them. Enforcing the boundary in the architecture upfront saves you from having to stay constantly vigilant.

---

## Lifting state up

I had two options for where React state should live:

- **Centralized** in the top-level React component.
- **Distributed** across individual components.

Distributing state sounded nice at first because I would not have to stare at a single file full of `useState` calls. The catch: components still needed to talk to each other, so data would have to bounce up and down through awkward interfaces (and I did not want global state because it makes testing painful).

![Initial component communication diagram](lifting-state-up.png)
_Source: [GitHub issue #8](https://github.com/sc420/interactive-computational-graph/issues/8)_

So I lifted all state into the top-level `GraphContainer` instead. Even though `GraphContainer` holds 15 `useState` hooks, it mostly acts like a switchboard and delegates the real logic to child components. Because state only flows top-down, unit tests became super easy to write since you just pass in different props.

---

## Testing an unmockable third-party component (ReactFlow)

I never wrote strict unit tests for past side projects, so this time I wanted to see what happens when _every_ component has tests. Writing them was tedious, tbh, but they caught a surprising number of regressions where a "tiny" new feature broke old behavior.

The real headache was testing third-party UI libraries, specifically **ReactFlow**. Just rendering ReactFlow in a test environment is hard, and simulating drag-to-connect between nodes is even worse. Mocking ReactFlow completely was not an option either, because it is the heart of the app and any integration bug there wrecks the UX.

My workaround was a side-door test helper, `ReactFlowGraphTestHelper`, rendered right alongside the real `ReactFlowGraph` in tests:

```tsx
<GraphContainer>
  {/* owns nodes & edges state */}
  <ReactFlowGraphTestHelper
    nodes={nodes}
    edges={edges}
    onConnect={handleConnect}
  />
  <ReactFlowGraph nodes={nodes} edges={edges} onConnect={handleConnect} />
</GraphContainer>
```

Inside unit tests, I interact with simple `TextField` and `Button` controls in `ReactFlowGraphTestHelper` to fire `onConnect`. `GraphContainer` thinks the event came from `ReactFlowGraph`, updates `nodes` and `edges`, and feeds them into the real `ReactFlowGraph` so I can verify nothing blows up.

The trade-off is that `onConnect` payloads from the helper have to stay in sync with what ReactFlow actually emits, so it could drift in the future. Still, it lets me test almost the entire integration loop.

---

## Extensibility: why values are strings, not numbers

Real ML frameworks like PyTorch ([`autograd`](https://pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html)) also use computational graphs, except their values are rarely single scalars. They are usually 2D+ tensors (e.g., batches of samples) so GPUs can parallelize the math.

To keep Core flexible enough for that, I pass node values around as **strings** instead of `number`. That way higher-dimensional data can be encoded as a string, and since users can define their own operations, they are free to decode and differentiate however they want.

The only part that still assumes scalar values is summing derivatives, which would need to be changed to element-wise addition for 2D+ data.

---

## Takeaways

- **Clean Architecture clicked for real.** Actually building with it showed me why the boundaries matter, not just in theory.
- **First time collaborating with AI.** React.js isn't my daily work, so ChatGPT helped a ton here. Imagining myself as different team members helped me break down complex tasks into more focused sessions. This is one of the most challenging and fun side projects I have built so far.
