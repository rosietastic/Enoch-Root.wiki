
**Troubleshooting**

The libenoch dynamic library should be installed within the standard library path or a location included within LD_LIBRARY_PATH. 

By default "sudo make install" installs libenoch to /usr/local/lib. 

Also, standard random number generator (RNG) devices such as /dev/random should be accessible by a user, but HRNG devices such as the TrueRNG3 require to have udev settings configured and the user with membership of the "dialout" group. Check respective HRNG installation instructions, but this may help :

	sudo usermod -a -G dialout $USER

er defaults to usage of the TrueRNG3 (if present) first, then the standard Linux device second. Both can be overruled by specifying another device with usage of the -r option. 

