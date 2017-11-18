notice Tutorials are Work in progress

# Tutorials

Lets first Explain what is you need to make a DCrypt var<br>
<br>
you can initialize it using two types<br>
1. without salt then salt is 4<br>
2. with salt<br>
<br>
an example<br>
DCrypt Crypt = new DCrypt(6,"Sum")
<br>
in that code 6 is salt and "Sum" is mode<br>
now lets go in some example<br>
<br>
Modes<br>
<br>
Sum<br>
in this mode every characters of Text will be summed with salt<br>
<br>
Minus
in this mode every characters of Text will be minus with salt<br>
<br>
Examples
Hello world
<br>
int slt = new Random.nextInt(30) // generating random numbers between 0 and 30 we need it for salt<br>
DCrypt Crypt = new DCrypt(slt, "Sum");// initializing Crypt with sum mode<br>
System.out.print(Crypt.Encrypt("Hello"));// Print's random charaters<br>
System.out.print(Crypt.Decrypt(Crypt.Encrypt("Hello")));// Decrypt's encrypted text<br>
<br>



