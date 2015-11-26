# Enigmava

## Introduction
Enigmava is an academic IT project. It is meant to be a Java application that emulates the Enigma machine.

## Enigma
Enigma was used during WWII by the Germans to communicate secretly with their army. It converts a clear message into a sequence of unintelligible characters. It is composed of three rotors -that makes consecutive linear transformations to the original message-, a reflector and a keyboard. The key of the algorithm consists in setting the initial position of each rotor and giving the sequence of their rotations. 

For instance, rotor 2 starts at the 7th position and will right-rotate 26 times. Then rotor 3 starts at the 23rd position and will left-rotate 26 times. Eventually rotor 1 starts at the 15th position and will right-rotate 26 times. 

The encryption and decryption processes are very similar.

## Functional Specifications
The program must follow the behaviour of the Enigma machine. That means it will:
* allow the user to set the key;
* allow the user to type a message;
* allow him to encrypt a message;
* allow him to decrypt a message;
* be user-friendly (GUI).

## Technical Specifications
Thus, 5 classes have been determined to match the functional specifications.
* Reflector;
* Rotor;
* Alphabet;
* Key;
* CryptAlgo.

All these classes have been packaged into _engine_.

 