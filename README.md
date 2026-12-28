# ![Weichen Lin — Shanghai skyline at dusk](./shanghai.svg)

I'm a former ByteDance developer based in Shanghai. I build small projects
for learning and fun, often with AI tools. Lately I've been writing a
compiler and finding out what it takes to keep a tiny OS running.

## What I'm building

### seed · `Rust` `LLVM`

I'm learning how compilers work by building a statically typed language.
My compiler, `seedc`, now compiles closures to native code. Next up are
algebraic data types, exhaustive pattern matching, and generics.

<details>
<summary>What exit code does this seed program return?</summary>

```text
def add(x: Int): Int => Int {
    y => x + y
}

def main(): Int {
    val plusTwo = add(2);
    plusTwo(40)
}
```

<details>
<summary>Reveal the answer</summary>

**42.** The closure keeps `x = 2` alive after `add` returns. When
`plusTwo(40)` runs, it adds that captured value to 40.

</details>
</details>

### SparrowOS · `Rust` `RISC-V` `QEMU`

A microkernel that runs on one or two virtual cores. Type `fault` in its
shell and a service tries to access memory it doesn't own. I'd like to
turn that experiment into a hands-on lesson in how the kernel isolates
a failing service.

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

I keep these four projects in private repositories.
