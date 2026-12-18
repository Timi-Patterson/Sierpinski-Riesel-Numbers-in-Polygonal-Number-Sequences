# Sierpiński Riesel Numbers in Polygonal Number Sequences
Coding work from research in finding Sierpiński, Riesel, and Sierpiński-Riesel Numbers in different Polygonal Number Sequences in the summer of 2025

This code was mainly used as a way to automate computations and gather information about the modulus of sequences quickly. While functions were created, much of the work required directly editing code, as it expanded in a way that was somewhat irregular and could not be easily made into universal functions. 

This code work uses the R libraries numbers and gmp.

The indexPeriod function defined in [Index Finder](Index_Finder.R) allows one to find where a number appears in a sequence, mainly used in a sequence modulo a number.

The functions defined in [Period Finder](Period_Finder.R) are used to evaluate a sequence by a list of moduli and find the period of the sequence modulo each number. This allows for a quick evaluation of a sequence for any moduli one may need to construct a covering.

The findPrimesAndCoverings function in [LCM Prime and Covering Finder](LCM_Prime_and_Covering_Finder.R) takes a least common multiple value and returns all of the primes that correspond to modulo in a covering of said LCM. This then allows for ease in creating coverings.

[SierRiesFinder](SierRiesFinder.R) is function that evaluates a list of remainders and moduli (i.e. a covering) and returns the list of indexes which satisfy all of the modulus equations. This allows one to input a covering, especially one where a sequence creates multiple remainders of a modulo that satisfy the same covering, and get all points where one can get the number one is searching for.

Later in the summer, after R proved to be too slow for the size of coverings that were being evaluated, especially when attempting to find Sierpiński-Riesel numbers in these sequences, I moved to Python. This Python code built off of code from previous years' researchers and was used mostly through directly inputting converings into the code itself, then running it, as coverings changed too much for a universal function to be created within the scope of the research. One example of how I used this Python code to find Sierpiński numbers in the Centered Tetrahedral numbers can be seen in [Multiple Chinese Remainder Theorem](MultipleChinese_SierRies_CenteredTetraHedral.py). This code includes a covering laid out and then an algorithm to break down groups of modulo and finding where in the sequence the covering is fulfilled. This is very similar to SierRiesFinder, but is more powerful and allows for an ease of changing the code for different coverings. 
