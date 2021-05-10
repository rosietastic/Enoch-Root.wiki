**How-to Scenarios**

Throughout the below scenarios and proposed steps, the phrases "securely held", "safely distributed" and "random numbers" are used. Here are some suggestions as to how these can be achieved in the context of the scenarios described :

"securely held" : It is essential that any transient areas used for one time pad storage are secure. Temporary (and not so temporary) local storage could include the use of encrypted file containers with a combination of physical security. Veracrypt provides this (with a container on a portable device), with an additional plausible deniability functionality available. 

"safely distributed" : It is essential that one time pads are distributed to their intended recipients safely and securely. While there are many methods of transmission and distribution available to achieve this, any method should be scrutinised to ensure that the one time pad is not susceptible to attack or compromise either "at rest" or "in transit". Physical delivery of the one time pad should not be discounted. It is very important that the same channel/method utilised for distribution of the encrypted file (where security may be less paramount) is not used for distribution of the one time pad. 

"random numbers" : As the "randomness" of the values that form the one time pad are fundamental to the integrity and obfuscation of the encrypted text, it is very important that the one time pad is based upon a strong mechanism for random number generation. Software based pseudo random number generators are of varying quality, driven by determined events, and require to be "seeded". Hardware generators are far more capable and are based upon physical phenomena such as "the avalanche effect" of semi conductors. Analogue to digital conversion is employed to capture this in a machine readable form. Hardware random number generation is often used to generate seeds for software random number generators or for relatively small keys. Hardware random number generation is typically much slower than its software counterpart. As one time pads are required to be a random as possible, the time overhead of producing a random one time pad is both required and essential. The Pyx Assessment mode of the er utility clearly shows the quality of the random numbers that form a one time pad, to provide comfort over produced encrypted output. 


**Challenge #1**
You want to generate a fixed length one time pad by means of random numbers from a TrueRNG3 (or the standard /dev/random device if a HRNG is not present). This one time pad is to be used for future file encryption usage. 

Solution
> er -G -s512M -pnew.otp

The produced one time pad is securely held, to be used only once, and safely distributed to the intended recipient of the forthcoming encrypted file. 
Later, the one time pad can be used to encrypt the clear file. 

> er -E -iclear.inp -pexisting.otp -oencrypted.out


**Challenge #2**
You want to encrypt a clear file by dynamically creating a one time pad (of the same length as the clear file) by using random numbers from the TrueRNG3 device (or the standard /dev/random device if a HRNG is not present). This is the only time the one time pad will be used to encrypt. 

Solution
> er -E -iclear.inp -pnew.otp -oencrypted.out

The produced one time pad is generated and used to encrypt the plain file. The one time pad is securely held, and safely distributed to the intended recipient by a different means than that used to transmit the produced encrypted file. 

**Challenge #3**
You want to encrypt a clear file by encrypting using an existing one time pad (of at least the same length as the clear file) by using a previously created one time pad. This is the only time the one time pad will be used to encrypt. 

Solution
> er -E -iclear.inp -pexisting.otp -oencrypted.out

The produced one time pad is generated and used to encrypt the plain file. The one time pad is securely held, and safely distributed to the intended recipient by a different means than that used to transmit the produced encrypted file. 

**Challenge #4**
You want to produce an alternate one time pad using an existing encrypted file with a new clear file to achieve plausible deniability when being forced to give up a working one time pad. 

Solution
The new clear file is smaller than the original clear file/one time pad that was used. The newly created one time pad can be used to reproduce the new clear file from the common encrypted file to achieve plausible deniability. 

> er -G -iclear2.inp -eexisting.enc -palternate_pd.otp -f

A scrutineer/interrogator can demand the one time pad required to decrypt the encrypted file. The captive can provide the newly created one time pad, which will decrypt to the new clear file and not the original clear file as originally intended. 

> er -D -iexisting.enc -palternate_pd.otp -oclear.out -size54376

As the one time pad is bigger than the intended clear file, the size parameter is used to limit the decryption to the required length. 

Away from the gaze of interrogation, the original clear file can of course be decrypted from the same encrypted file, using the original one time pad. 

> er -D -iexisting.enc -poriginal.otp -oclear.out

**Challenge #5**
Comfort needs to be gained that a one time pad is constructed of random numbers, that are "random enough" to repel attack. 

Solution 
> er -P -pexisting.otp

Tests are performed that result in an overall assessment of the composition of the one time pad. 