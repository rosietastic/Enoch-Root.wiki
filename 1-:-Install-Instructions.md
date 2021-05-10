**Install Instructions**

The repository can be cloned using :

	git clone https://github.com/rosietastic/Enoch-Root

or downloaded from
		https://github.com/rosietastic/Enoch-Root.git

The libenoch dynamic shared library can be created and installed by

	cd ~/Enoch-Root/projects/libenoch 
	./configure
	make
	sudo make install
	sudo ldconfig


The er command line utility (which is dependent on libenoch) can be created and installed by

	cd ~/Enoch-Root/projects/er
	./configure
	make
	sudo make install


Also, for convenience, project details of both the dynamic library "libenoch" and the "er" command line utility are included for use with the Geany IDE environment, with dependent commands that utilise the GCC C compiler. 
Details are included within the ~/Enoch-Root/projects/er.geany and ~/Enoch-Root/projects/libenoch.geany files. For use with Geany, ensure your base path (under the projects/properties menu) is set to your /home/$USER/Enoch-Root directory. Build commands are included for compile and link on this basis.

Tested on Debian Buster for ARM

