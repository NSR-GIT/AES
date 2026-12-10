# EX-8-ADVANCED-ENCRYPTION-STANDARD ALGORITHM
# Aim:
To use Advanced Encryption Standard (AES) Algorithm for a practical application like URL Encryption.

# ALGORITHM:
AES is based on a design principle known as a substitution–permutation.
AES does not use a Feistel network like DES, it uses variant of Rijndael.
It has a fixed block size of 128 bits, and a key size of 128, 192, or 256 bits.
AES operates on a 4 × 4 column-major order array of bytes, termed the state
# PROGRAM:

```
#include <stdio.h>
#include <stdint.h>
#include <string.h>

uint32_t feistel(uint32_t r, uint32_t k) {
    return ((r << 4) ^ (r >> 5) ^ k) + (r ^ 0x5A827999);
}

void des_block(uint32_t *L, uint32_t *R, uint64_t key, int decrypt) {
    for (int i = 0; i < 16; i++) {
        int round = decrypt ? (15 - i) : i;
        uint32_t subkey = (uint32_t)((key >> (round % 32)) ^ (key >> (32 - (round % 32))));
        uint32_t temp = *R;
        *R = *L ^ feistel(*R, subkey);
        *L = temp;
    }
    uint32_t swap = *L; *L = *R; *R = swap;
}

int main() {
    char msg[256] = {0};
    uint64_t key = 0x133457799BBCDFF1ULL;

    printf("Enter message: ");
    fgets(msg, sizeof(msg), stdin);
    msg[strcspn(msg, "\n")] = 0; // Remove trailing newline

    int len = strlen(msg);
    // Round length up to the nearest multiple of 8 bytes (zero-padding)
    int padded_len = ((len + 7) / 8) * 8;
    if (padded_len == 0) padded_len = 8;

    uint32_t L[32], R[32];
    int blocks = padded_len / 8;

    // Encrypt block by block (8 characters at a time)
    printf("Encrypted (Hex): ");
    for (int b = 0; b < blocks; b++) {
        memcpy(&L[b], msg + (b * 8), 4);
        memcpy(&R[b], msg + (b * 8) + 4, 4);
        des_block(&L[b], &R[b], key, 0);
        printf("%08X %08X ", L[b], R[b]);
    }

    // Decrypt block by block
    char dec[256] = {0};
    for (int b = 0; b < blocks; b++) {
        des_block(&L[b], &R[b], key, 1);
        memcpy(dec + (b * 8), &L[b], 4);
        memcpy(dec + (b * 8) + 4, &R[b], 4);
    }

    printf("\nDecrypted: %s\n", dec);
    return 0;
}
```
## OUTPUT :
<img width="751" height="289" alt="image" src="https://github.com/user-attachments/assets/b9882cb8-b65b-4481-93a9-53e9da3ae7d9" />

## RESULT : 
The program is executed successfully
