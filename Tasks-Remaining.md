1. A cipher text parser. - Sandeep [IN PROGRESS]

2. Pull the english-words.txt dictionary file into the project. - Charley [DONE]

3. An efficient data structure to hold that dictionary.  - Sandeep [IN PROGRESS]

4. Functions for grouping plaintext and cipher text words by their word length. - NO ONE [NOT STARTED]

5. Some algorithm that can find repeating sequences in the cipher text. - NO ONE [NOT STARTED]

6. We need some way to represent all the possible letters [a-z] a single cipher text symbol could be. As we go through our cryptanalysis, we eliminate letters. (What I mean is if we find A=23, we know 0-22 and 24-102 are NOT A). A singleton with a simple two-dimensional array of bit flags with [a-z] for the columns and [0-102] for the rows would take the least amount of memory and be the quickest to access. - David [NOT STARTED]