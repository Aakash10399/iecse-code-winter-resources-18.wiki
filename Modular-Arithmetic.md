# Modular Arithmetic
Modular Arithmetic is another important concept in the field of computer science. For example, we use modular arithmetic to manage the problem of overflow in data types. To fully understand modular arithmetic, we'll define a relation on the set of integers that is compatible with operations addition, subtraction and multiplication. The relation can be defined as, \
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/c5cfa7bf9486797d6337650b0bdfb4810484c35a)

The number n is defined as the modulus of congruence. The congruence relation can be written as,


![](https://wikimedia.org/api/rest_v1/media/math/render/svg/ea0c21cc5725087624ad05071fd1aa4f95fb41b5)

b need not be the remainder of the division of a by n. More precisely, what the above statement asserts is that a and b have the same remainder when divide by n. That is,

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/0106d22cd2b6f9ef4065d63dda0440898855e73f)

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/587341476f652643773a01adf8dcbae6ee74422a)

Subtracting both the equations, 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/2f6e29ef3117cee2a4eb694de9192b2aab49230b)

For example,

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/8d7504a82e08363fe4ee1c7b0c93696333cb3256)

This asserts that both 38 and 14 give us the same remainder when divided by 12.
Now that we have defined what the relation is, let's define some of the important properties of this relation. 

* Reflexivity : ![](http://latex2png.com/output//latex_d69e205376d0fdbedd82fa6241b4bed4.png)
* Symmetry : ![](http://latex2png.com/output//latex_4f2684498f60ef5d00f0b903e8708979.png)
* Transitivity : ![](http://latex2png.com/output//latex_eb4d5c1d5b0711b6dac4a3eda45a2885.png)

Consider ![](http://latex2png.com/output//latex_bb7749fee407a592d95c0e4401970eac.png)   and   ![](http://latex2png.com/output//latex_5b80e5e28ea8d5092e4c588fb0ed1521.png)   and   ![](http://latex2png.com/output//latex_0f2cc24abd1ba24d18bfae4737cb9250.png), then:
+ ![](http://latex2png.com/output//latex_6a1760225601932189329216680fbbc1.png)
+ ![](http://latex2png.com/output//latex_f0ea5340853824d5be0fc4cd7a0ff54d.png)
+ ![](http://latex2png.com/output//latex_a98c09f75e357c245c732e5d0e680cef.png)
+ ![](http://latex2png.com/output//latex_eb462ab36034c268145827b03720b1b5.png)
+ ![](http://latex2png.com/output//latex_2e0fbe811a75eb968951e6d66e432fa8.png)
+ [Modular Exponentiation](https://www.geeksforgeeks.org/modular-exponentiation-power-in-modular-arithmetic/) , you may find the derivation [here](https://www.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation).

# Modular Inverse

What is a modular inverse? 

In modular arithmetic we do not have a division operation. However, we do have modular inverses.
+ The modular inverse of A (mod C) is A^-1
+ (A * A^-1) ≡ 1 (mod C) or equivalently (A * A^-1) mod C = 1
+ Only the numbers coprime to C (numbers that share no prime factors with C) have a modular inverse (mod C)

How to find the modular inverse? 

### A naive method of finding a modular inverse for A (mod C) is: 

step 1. Calculate A * B mod C for B values 0 through C-1 

step 2. The modular inverse of A mod C is the B value that makes A * B mod C = 1 

Note that the term B mod C can only have an integer value 0 through C-1, so testing larger values for B is redundant. 

Check out the implementation [here](https://www.geeksforgeeks.org/multiplicative-inverse-under-modulo-m/) 

### A better method would be to use Fermat's little theorem 

``` Fermat’s little theorem states that if p is a prime number, then for any integer a, the number a^p – a is an integer multiple of p. ``` 

We can use this theorem to calculate the modular inverse, 

``` 
a^(m-1) ≡ 1 (mod m) 

If we multiply both sides with a^(-1), we get 

a^(-1) ≡ a^(m-2) (mod m) 
```

Check out the implementation [here](https://www.geeksforgeeks.org/fermats-little-theorem/) 