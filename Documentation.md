# Overview
All **PRNG** or **RNG** have implement interface `IRNG`.

All RNG's can be divided into 2, based on internal state:
* **Random 32-bit**
* **Random 64-bit**

Here's the struture:
* IRNG
  * Random32
    * rng 32 bit
  * Random64
    * rng 64 bit

# Here's list of method you can use.
* [AlgorithmName()](#AlgorithmName)
* [Reseed()](#Reseed)
* [NextBoolean()](#NextBoolean)
* [NextByte()](#NextByte)
* [NextByte(byte lower, byte upper)](#NextBytebyte-lower-byte-upper)
* [NextBytes(int length)](#NextBytesint-length)
* NextInt()
* NextInt(uint lower, uint upper)
* NextLong()
* NextLong(ulong lower, ulong upper)
* NextDouble()
* NextDouble(double lower, double upper)

## AlgorithmName()
Return the name of the algorithm this RNG implements.

## Reseed()
Seed the internal state from `System.Security.Cryptography.RNGCryptoServiceProvider`.

If you want to manually seed the RNG or internal state, please create new instance. Because all RNG have different how they accept the seed, some accept 1 seed and some accept multiple seed.

## NextBoolean()
Return a random ```C# true ``` or ```C# false ```.

## NextByte()
Return a random value from 0 to 255.

## NextByte(byte lower, byte upper)
Return random number between `lower` and `upper` but the value must be in range 0 to 255.
* Parameter
 * lower 
   The lower bound or minimal value to generate

## NextBytes(int length)
 