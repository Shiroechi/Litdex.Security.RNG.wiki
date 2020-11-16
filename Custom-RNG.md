You can create your own RNG. It's easy to set up.

Here the step:
1. Inherit `Random32` or `Random64`.
2. Add constructor and or destructor.
3. Add a member or field to store the `seed`.
4. Override the `Next` method. This is the internal state of RNG's and the place you implement your algorithm.
5. Don't forget to override `AlgorithmName` method or the name will be base class.
6. Override the other method if you want to change the algorithm.
