# EX-NO-12-ELGAMAL-ALGORITHM

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:

1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of solving the discrete logarithm problem.

2. Initialization:
   - Select a large prime \( p \) and a primitive root \( g \) modulo \( p \) (these are public values).
   - The receiver chooses a private key \( x \) (a random integer), and computes the corresponding public key \( y = g^x \mod p \).

3. Key Generation:
   - The public key is \( (p, g, y) \), and the private key is \( x \).

4. Encryption:
   - The sender picks a random integer \( k \), computes \( c_1 = g^k \mod p \), and \( c_2 = m \times y^k \mod p \), where \( m \) is the message.
   - The ciphertext is the pair \( (c_1, c_2) \).

5. Decryption:
   - The receiver computes \( s = c_1^x \mod p \), and then calculates the plaintext message \( m = c_2 \times s^{-1} \mod p \), where \( s^{-1} \) is the modular inverse of \( s \).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large prime field, making it secure for encryption.

## Program:
```
#include <stdio.h>

int power(int a, int b, int p)
{
    int result = 1;

    for (int i = 0; i < b; i++)
        result = (result * a) % p;

    return result;
}

int inverse(int a, int p)
{
    for (int i = 1; i < p; i++)
    {
        if ((a * i) % p == 1)
            return i;
    }
    return -1;
}

int main()
{
    int p = 23, g = 5;
    int x = 6, k = 3, m;

    int y, c1, c2, s, decrypted;

    printf("Enter message (number less than %d): ", p);
    scanf("%d", &m);

    y = power(g, x, p);

    c1 = power(g, k, p);
    c2 = (m * power(y, k, p)) % p;

    s = power(c1, x, p);
    decrypted = (c2 * inverse(s, p)) % p;

    printf("\nPublic Key: %d", y);
    printf("\nPrivate Key: %d", x);
    printf("\nEncrypted Message: (%d, %d)", c1, c2);
    printf("\nDecrypted Message: %d\n", decrypted);

    return 0;
}
```

## Output:
<img width="1911" height="788" alt="image" src="https://github.com/user-attachments/assets/e8d8ce13-26d2-4fc2-b5f0-1725a602652b" />


## Result:
The program is executed successfully.
