**er Usage**

> er -h

er : Equivocable dual acronym "Encrypt Right"/"Enoch Root" (v0.1;libenoch:v0.1)

er : -G : Generate OTP/PD OTP, -E : Encrypt, -D : Decrypt, -P : Pyx

[-i inputfile] [-e inputfile] [-p otp file] [-o outputfile]

[-s size] [-r devname] [-v] [-b] [-f] [-h]

-G -s -pfsp || -G -ifsp -efsp -pfsp -f

[-G -s1M -pnew.otp]

[-G -iclear.in -eexisting.enc -pnew.otp -f]

-E -ifsp -pfsp -ofsp || -E -ifsp -pnewfsp -ofsp

[-E -iclear.in -pexisting.otp -oencrypted.out]

[-E -iclear.in -pnew.otp -oencrypted.out]

-D -ifsp -pfsp -ofsp || -D -ifsp -pfsp -ofsp -s

[-D -iencrypted.in -pexisting.otp -oclear.out]

[-D -iencrypted.in -pexisting.otp -oclear.out -s1M]

-P -pfsp -b || -P -pfsp -ofsp -b

[-P -pexisting.otp] [-b]

[-P -pexisting.otp -oterse.rpt] [-b]

-v : Verbose output, -r : RNG device, -b : Pyx binary mode, -f : Fill PD OTP

**er Examples**

Generate a new OTP by specifying size:

> er -G -s512M -pnew.otp

Generate a new OTP from a clear file and an encrypted file for plausible deniability:

> er -G -iclear.inp -eexisting.enc -pnew_pd.otp

Encrypt a clear file with an existing OTP to create a new encrypted file:

> er -E -iclear.inp -pexisting.otp -oencrypted.out

Encrypt a clear file with a dynamically created OTP to create a new encrypted file:

> er -E -iclear.inp -pnew.otp -oencrypted.out

Decrypt an input encrypted file with an existing OTP to create a clear file:

> er -D -iencrypted.inp -pexisting.otp -oclear.out

Perform an assessment of an input OTP; the "Pyx Assessment" for ascertaining worthiness of random numbers:

> er -P -pexisting.otp

Additional flags include verbose output (-v), selection of pyx assessment byte or binary mode (-b) and the selection of a specific Linux device for random number input (-r). Plausibly deniable one time pads can be "filled" with random data, by use of the (-f) flag to match the size of the original one time pad, if the target alternate clear file is smaller than the original.