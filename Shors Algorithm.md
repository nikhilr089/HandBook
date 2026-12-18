# **Shor's Algorithm – Explained step by step**

**Shor's algorithm is a quantum computing algorithm that can efficiently factor large integers and solve discrete logarithm problems.**

Why is this important?

Because two widely used cryptographic systems, RSA and ECC, depend on mathematical problems that Shor's algorithm can solve efficiently on a sufficiently powerful, fault-tolerant quantum computer.

Let's understand how it works from the beginning.

## **1. First, understand the factoring problem**

Suppose I give you:

\\[ N = 15 \\]

You need to find two prime numbers whose multiplication gives 15.

\\[ 15 = 3 \times 5 \\]

Easy, right?

Now imagine:

\\[ N = 987654321987654321 \\]

Finding its prime factors becomes much harder as the number grows.

RSA uses extremely large numbers, making this problem practically infeasible for classical computers when secure parameters are used.

**Shor's algorithm provides a quantum approach to solving this factoring problem efficiently.**

## **2. How does a traditional computer solve it?**

A traditional computer might try possible divisors:

- Is it divisible by 2?
- Is it divisible by 3?
- Is it divisible by 5?
- Is it divisible by 7?
- Continue...

This is called trial division.

More sophisticated classical factoring algorithms are much faster than trial division, but factoring sufficiently large RSA numbers remains computationally infeasible.

## **3. What makes Shor's algorithm different?**

Here is the interesting part.

Shor's algorithm doesn't simply try every possible factor.

It converts the factoring problem into another problem called **period finding**.

This is the central idea behind the algorithm.

## **4. What is period finding?**

Let's use a small example.

We want to factor:

\\[ N=15 \\]

Choose a number relatively prime to 15:

\\[ a=2 \\]

Now calculate:

\\[ f(x)=2^x \bmod 15 \\]

Here, `mod 15` means the remainder after dividing by 15.

Let's calculate:

| x | Calculation | Result |
| - | ----------- | ------ |
| 0 | 2⁰ mod 15   | 1      |
| 1 | 2¹ mod 15   | 2      |
| 2 | 2² mod 15   | 4      |
| 3 | 2³ mod 15   | 8      |
| 4 | 2⁴ mod 15   | 1      |
| 5 | 2⁵ mod 15   | 2      |
| 6 | 2⁶ mod 15   | 4      |
| 7 | 2⁷ mod 15   | 8      |

Notice something?

**The sequence repeats!**

# **1**

# **2**

# **4**

# **8**

1 → 2 → 4 → 8 → 1 → 2 → 4 → 8 ...

The repeating interval is 4.

Period r = 4

Mathematically:

\\[ 2^4 \bmod 15=1 \\]

So the period is:

\\[ r=4 \\]

This is the key discovery that Shor's algorithm needs.

## **5. How do we get the factors from the period?**

We now have:

- N = 15
- a = 2
- r = 4

Since r is even, calculate:

\\[ a^{r/2}=2^{4/2}=2^2=4 \\]

Now calculate two greatest common divisors (GCDs):

\\[ p=\gcd(4-1,15) \\]

\\[ p=\gcd(3,15)=3 \\]

And:

\\[ q=\gcd(4+1,15) \\]

\\[ q=\gcd(5,15)=5 \\]

# **15 = 3 × 5**

We successfully factored 15 using the period.

That's the mathematical trick behind Shor's algorithm!

## **6. But where does the quantum computer come in?**

You might be thinking:

"If we can calculate the sequence using a normal computer, why do we need a quantum computer?"

Excellent question.

Finding the period for a small number like 15 is easy classically.

Finding the period for the enormous numbers used in RSA is where classical computation becomes impractical.

A quantum computer uses two important concepts:

**A. Quantum superposition**

A qubit can represent a quantum state involving a combination of 0 and 1.

Using quantum gates, Shor's algorithm prepares a superposition of many possible input values.

**B. Quantum Fourier Transform (QFT)**

The QFT helps extract periodic structure from the quantum state.

It produces measurement outcomes that reveal information about the period.

The quantum computer doesn't simply calculate every answer and print them all. Measurement gives a probabilistic result, and the algorithm may need repeated runs and classical post-processing to recover the period.

## **7. Complete Shor's algorithm workflow**

1. **Input the number N**

   Example: N = 15.
2. **Choose a random number a**

   Choose a = 2, where GCD(2,15) = 1.
3. **Quantum superposition and modular exponentiation**

   Prepare quantum states representing multiple inputs and calculate the modular exponential function.
4. **Apply Quantum Fourier Transform**

   Extract information about the repeating period.
5. **Measure the quantum state**

   Obtain a result that can help recover the period using classical mathematical techniques.
6. **Calculate the GCD**

   Use the recovered period to calculate the factors.
7. **Recover the prime factors**

   For our example: 3 and 5.

## **8. Why does this threaten RSA?**

RSA works using two large prime numbers.

For example, in a simplified RSA example:

1. Choose two prime numbers.
2. Multiply them to generate a public modulus.
3. Publish the modulus as part of the public key.
4. Keep the private key secret.

An attacker who can factor the modulus can potentially recover the private key.

Shor's algorithm threatens this mathematical foundation.

ECC is also vulnerable because Shor's algorithm can solve the elliptic-curve discrete logarithm problem.

## **9. How this connects to PQC**

## **The cryptography transition**

Vulnerable to Shor's algorithm

**Traditional public-key cryptography**

- RSA
- ECDH
- ECDSA

Designed to resist known quantum attacks

**Post-quantum cryptography**

- ML-KEM
- ML-DSA
- SLH-DSA

One important clarification: Shor's algorithm is not something today's ordinary computers can run to break real-world RSA keys. Doing that requires a sufficiently large, fault-tolerant quantum computer, which remains a major engineering challenge.

## **10. What should you learn next?**

I recommend understanding these concepts in this order:

1. Binary numbers and qubits.
2. Classical bits vs quantum bits.
3. Superposition.
4. Quantum entanglement.
5. Quantum gates (Hadamard, CNOT).
6. Quantum Fourier Transform.
7. Shor's algorithm implementation.

**My suggestion:** Let's learn superposition next. It's the foundation for understanding how Shor's algorithm works internally, rather than just memorising its mathematical steps.