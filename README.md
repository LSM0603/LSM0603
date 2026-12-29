# ![Weichen Lin — Shanghai skyline at dusk](./shanghai.svg)

I'm a former ByteDance developer based in Shanghai. I learn by building
small projects, often with AI tools. Lately I've been exploring how
compilers and algebra systems transform expressions, one step at a time.

## What I'm building

### seed · `Rust` `LLVM`

I'm building a statically typed language that compiles to native code.
`seedc` now checks pattern matches for missing cases and compiles generic
functions. I also wrote a tracing garbage collector. Next I'd like to
give seed a module system and a small standard library.

<details>
<summary>What exit code does this seed program return?</summary>

```text
def main(): Int {
    val names = Array("Shanghai", "上海");
    40 + names.get(1).length()
}
```

<details>
<summary>Reveal the answer</summary>

**42.** Index `1` selects `"上海"`. Those two characters take six bytes
in UTF-8, but seed's `length()` counts Unicode scalar values. It returns 2.

</details>
</details>

### LambdaMath · `Haskell`

Given `2 * (3 + 4)`, would you add first or distribute the 2?
My algebra prototype records which rule changed which part of the
expression. Next I want to replay each route to `14` in the terminal.

### SparrowOS · `Rust` `RISC-V` `QEMU`

A microkernel that runs on one or two virtual cores. Type `fault` in its
shell and a service tries to access memory it doesn't own. I'd like to
turn that experiment into a hands-on lesson in how the kernel isolates
a failing service.

### MerchFlow · `Java` `RocketMQ`

What if a cancellation arrives before the original product submission?
I'm testing how a product selection service handles duplicate and
out-of-order messages. Buyers can already select products and request
samples. Next I'd like to add sample reviews and quality checks.

### QuantLab · `Python` `TypeScript`

How often do yesterday's leading stocks stay ahead of the market?
I built a local workbench to replay China's A-share market one day at
a time. I can screen stocks using only the data available on a given
day, then follow that same group through the next few sessions.

### SeedForge · `Solidity` `Foundry`

A crowdfunding experiment on a local test chain. Hit the goal and the
treasury gets the funds. Fall short and each backer can claim a refund.
Next I'd like to try a treasury where two of three signers must approve
each payment.

---

I keep these projects in private repositories.
