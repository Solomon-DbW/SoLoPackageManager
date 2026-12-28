# Testing SLPM

#### Make it Executable
`chmod +x slpm-build`

#### Test SLPM
`#Create a source directory with a sample binary  
mkdir -p hello-world-src/usr/bin  
echo -e '#!/bin/sh\n echo "Hello, Custom Package Manager!"' > hello-world-src/usr/bin/hello  
chmod +x hello-world-src/usr/bin/hello  

#Build the package  
./slpm-build --name hello-world --version 1.0.0 --src-dir hello-world-src --dependencies libc6  
`

Resulting in `hello-world-1.0.0.slpm`
