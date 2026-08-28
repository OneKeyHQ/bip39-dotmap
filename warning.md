 With the BIP39 implementation, here are the steps we take to generate 12 or 24 words.
 
1) You have your random entropy (in bytes). This will normally be 128 bits or 256 bits. Thats 128 or 256 1's and 0's. 
3) You need to then create a 'checksum' which is additional bits of data to verify that your words are valid and secure. So you put that random entropy into an algorythm called "Sha256" and it geenrates more random bytes. That should give you that digest (an output) of 256 bytes. Let's call that output "HASH_DIGEST". For visual example in binary,
5) Convert "HASH_DIGEST" into binary numbers, 1's and 0's. Let's call that "HASH_DIGEST_BINARY".

    HASH_DIGEST_BINARY = ●●●○○●●●○○○●○○●●○○●●○○●●○●●○●●●○○●●○

7) Convert your original entropy into binary also. Let's call that "ENTROPY_BINARY".For visual example in binary.

    ENTROPY_BINARY = ○○●●○●●●○○●●○●○○●●
   
9) Depending on the number of bits of entropy you originally had, maybe 128 bits (which is 12 words) or 256 bits (which is 24 words) you have to take out of the "HASH_DIGEST_BINARY" the first 4 bits (for the 12 words) or 8 bits (for the 24 words). Let's call that extracted amount "CHECKSUM". For visual example in binary.
  
    CHECKSUM = ●●●○ ~~| ○●●●○○○●○○●●○○●●○○●●○●●○●●●○○●●○~~ (we only take the first 4 bits and discard the rest)
   
11) You then add that CHECKSUM binary to the end of your original ENTROPY_BINARY. So you go from 128 bits to now 132 bits, or from 256 bits to 264 bits. For visual example in binary.

    COMBINED_ENTROPY_AND_CHECKSUM = ENTROPY_BINARY + CHECKSUM => ○○●●○●●●○○●●○●○○●●○●○○○●○ | ●●●○
    
13) The final step with those 132 bits or 264 bits is to split them into 12 pieces for 12 words or 24 pieces for 24 words. The point is that at the end, you should have different pieces (words) where each chunks is 11 bits. Each 11 bit is a word. For visual example in binary.

    WORD_CHUNKS = ○○●,●○●●,●○○● | ●○●,○○●●,●●●○

    The end result from our visual demonstration is 2 words.

With these 11 bits, we have 2048 combinations, and that's how we get 2048 words. BUT, and listen carefully, the first word in this bip39 wordlist is "abandon", but that is represented as:

| ○○○ | ○○○○ | ○○○○ |

The first number in any list in computer coding is always 0, not 1. In this bip39-dotmap, the first number is:

| ○○○○ | ○○○○ | ○○○● |

So we have an 'off by one' issue. So just be aware that what you punch in the holes of your plate does NOT correspond to the actual binary of your word. The word on your seed might be "ability" but on this dotmap, it would be "abandon". It's called an 'off by one' error.

So looking at the two words we demonstrated above, what it actually is would be:

○○●,●○●●,●○○● | ●○●,○○●●,●●●○

      441     |    1342        <= The Binary number is correct

      damp    |  pond          <= The word it should be in BIP39 should be these given that the first word is 0

      damage |  police         <= These are the words it turns out to be if you don't factor in that the first word is the "0" entry in an array.
      
All of this explanation is to clarify that you should NOT conflate what's going on in this dotmap with what actually happens when generating a seed. Using the seed plate and the map is totally fine as a backup, but don't use it beyond that.
