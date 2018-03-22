# Permission values

## Rules

Every permission is a four figures binary number from `0b0000` to `0b1111`, from `0` to `15` in decimals.
The first two figures are related to `write` permissions, the last two to `read` permissions.

For each read or write access combinations are:
 * `0b00` - Deny access
 * `0b01` - Mine
 * `0b10` - Block
 * `0b11` - Allow access  

## Fomula

If `X` is the permission value then:

* `X >> 0 & 0b11` will give us `read` permissions
* `X >> 2 & 0b11` will give us `write` permissions
  
## Table

Binary | Decimal | Write | Read 
------ | ------- | ----  | -----
0b0000 | 0       | No    | No 
0b0001 | 1       | No    | Mine 
0b0010 | 2       | No    | Block
0b0011 | 3       | No    | Yes
0b0100 | 4       | Mine  | No 
0b0101 | 5       | Mine  | Mine 
0b0110 | 6       | Mine  | Block 
0b0111 | 7       | Mine  | Yes 
0b1000 | 8       | Block | No 
0b1001 | 9       | Block | Mine 
0b1010 | 10      | Block | Block 
0b1011 | 11      | Block | Yes 
0b1100 | 12      | Yes   | No 
0b1101 | 13      | Yes   | Mine 
0b1110 | 14      | Yes   | Block 
0b1111 | 15      | Yes   | Yes 
