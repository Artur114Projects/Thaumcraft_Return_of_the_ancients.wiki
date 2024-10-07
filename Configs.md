# Difficulty Settings 
## speedAmplifier
the level of speed effect given to enemies [more details](https://github.com/Artur114Projects/Thaumcraft_Return_of_the_ancients/wiki/Acient-world#positive-effects)
## additionalOffset
changes the chance of penetration [more details](https://github.com/Artur114Projects/Thaumcraft_Return_of_the_ancients/wiki/Acient-world#armor-penetration)
## iaAddSpeedEffectToBoss
I think it's clear from the title [more details](https://github.com/Artur114Projects/Thaumcraft_Return_of_the_ancients/wiki/Acient-world#positive-effects)
## baseChange
basically useless, I don't know why I added this
## ignoringOffset
[refers to armor penetration](https://github.com/Artur114Projects/Thaumcraft_Return_of_the_ancients/wiki/Acient-world#armor-penetration), does not affect the chance of penetration, affects its sharpness,  
with a value of 25 you can be penetrated 3 times in a row, if the value is 12 then 7 times
## incineratorActivationSpeed
how many ticks does it take for the incinerator to activate
# Client Settings
## useStaticImageOnLoadingGui
replaces gif in gui downloads with static image
# Portal settings
## isGen
if the value is false then the portal will not be generated
## isRandomGenerate
if true then the portal will be generated randomly
### generationRange
generation radius in chunks, works if isRandomGenerate = true (does not work correctly)
### chunkX & chunkZ
works if isRandomGenerate = false, settings for the generation location in chunks
## y
The degree of penetration of the portal into the ground