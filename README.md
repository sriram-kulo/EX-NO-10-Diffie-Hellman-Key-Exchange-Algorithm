# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```
#include <ctype.h>
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

#define MAX_PRIME 46340U

static int read_uint(const char *prompt, unsigned int *value)
{
	char line[128];
	char *start, *end;
	unsigned long parsed;

	printf("%s", prompt);
	if (!fgets(line, sizeof line, stdin))
		return 0;

	start = line;
	while (isspace((unsigned char)*start))
		++start;
	if (*start == '-')
		return 0;

	errno = 0;
	parsed = strtoul(start, &end, 10);
	if (start == end || errno == ERANGE || parsed > UINT_MAX)
		return 0;
	while (isspace((unsigned char)*end))
		++end;
	if (*end != '\0')
		return 0;

	*value = (unsigned int)parsed;
	return 1;
}

static int is_prime(unsigned int value)
{
	if (value < 2)
		return 0;
	for (unsigned int divisor = 2; divisor <= value / divisor; ++divisor) {
		if (value % divisor == 0)
			return 0;
	}
	return 1;
}

static unsigned int mod_pow(unsigned int base, unsigned int exponent,
							unsigned int modulus)
{
	unsigned long long result = 1;
	unsigned long long factor = base % modulus;

	while (exponent > 0) {
		if (exponent & 1U)
			result = (result * factor) % modulus;
		factor = (factor * factor) % modulus;
		exponent >>= 1;
	}
	return (unsigned int)result;
}

static int is_primitive_root(unsigned int g, unsigned int p)
{
	for (unsigned int exponent = 1; exponent < p - 1; ++exponent) {
		if (mod_pow(g, exponent, p) == 1)
			return 0;
	}
	return mod_pow(g, p - 1, p) == 1;
}

int main(void)
{
	unsigned int p, g, alice_private, bob_private;
	unsigned int alice_public, bob_public, alice_secret, bob_secret;

	if (!read_uint("Enter prime p (5-46340): ", &p) ||
		!read_uint("Enter primitive root g: ", &g) ||
		!read_uint("Enter Alice's private key: ", &alice_private) ||
		!read_uint("Enter Bob's private key: ", &bob_private)) {
		fprintf(stderr, "Invalid integer input.\n");
		return 1;
	}

	if (p < 5 || p > MAX_PRIME || !is_prime(p)) {
		fprintf(stderr, "p must be a prime between 5 and %u.\n", MAX_PRIME);
		return 1;
	}
	if (g < 2 || g > p - 2 || !is_primitive_root(g, p)) {
		fprintf(stderr, "g must be a primitive root modulo p.\n");
		return 1;
	}
	if (alice_private < 2 || alice_private > p - 2 ||
		bob_private < 2 || bob_private > p - 2) {
		fprintf(stderr, "Private keys must be between 2 and p - 2.\n");
		return 1;
	}

	alice_public = mod_pow(g, alice_private, p);
	bob_public = mod_pow(g, bob_private, p);
	alice_secret = mod_pow(bob_public, alice_private, p);
	bob_secret = mod_pow(alice_public, bob_private, p);

	printf("\nPublic parameters: p = %u, g = %u\n", p, g);
	printf("Alice's public key: %u\n", alice_public);
	printf("Bob's public key:   %u\n", bob_public);
	printf("Alice's shared secret: %u\n", alice_secret);
	printf("Bob's shared secret:   %u\n", bob_secret);

	if (alice_secret != bob_secret) {
		fprintf(stderr, "Key exchange failed: shared secrets do not match.\n");
		return 1;
	}
	printf("Key exchange successful: both parties share the same secret.\n");
	return 0;
}
```


## Output:

<img width="536" height="226" alt="image" src="https://github.com/user-attachments/assets/f93425f2-cdc8-46fd-ae21-fbe3668578f8" />


## Result:
  The program is executed successfully

