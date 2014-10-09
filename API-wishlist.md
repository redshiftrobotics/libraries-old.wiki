This is a list of breaking changes that we want to perform on the API, for when we change it using the policies set in the [SAAS versioning policy][1].

 * Use `enum`s and `struct`s
 * Fix inconsistent `SomethingEncoderPosition` and `SomethingPosition` (where `Something` is either `Get` or `Set`). This problem occurs in `I2C.h` and `Motors.h`, possibly among others.

 [1]: https://github.com/saasrobotics/Libraries/wiki/Versioning-policy
