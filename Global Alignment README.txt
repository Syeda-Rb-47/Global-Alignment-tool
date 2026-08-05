Global Alignment (Needleman-Wunsch)

This project takes two DNA sequences and finds the best way to line them up, using the Needleman-Wunsch algorithm. Given a match score, a mismatch penalty, and a gap penalty, the script works out how similar the two sequences are and shows exactly where they align, where they differ, and where gaps need to be inserted to get the best possible score.

Overview

The core of the program is a scoring matrix. Every cell in this matrix represents the best score achievable for aligning part of the first sequence with part of the second. The matrix is built one cell at a time, and each cell only has three possible ways to be reached: diagonally, from a match or mismatch between two letters; from above, representing a gap in the second sequence; or from the left, representing a gap in the first sequence. At every cell, the algorithm simply picks whichever of these three options gives the highest score. By the time the matrix is complete, the bottom right cell holds the best possible alignment score for the two full sequences.

Traceback

Once the matrix is built, the program works backward through it to reconstruct the alignment itself. Starting from the bottom right corner, it retraces the path that led to each cell's value, rebuilding the sequences step by step until it reaches the top left corner. Because more than one path can sometimes produce the same optimal score, the traceback doesn't stop at the first path it finds, it follows every valid path, which is why the program can return several equally optimal alignments instead of just one.

Usage

Running the script is straightforward. It prompts for the two DNA sequences (only A, C, G, and T are accepted), followed by the match score, mismatch penalty, and gap penalty. The match score must be positive, and the mismatch and gap penalties must both be negative, this is what keeps the algorithm behaving correctly, rewarding matches and penalizing everything else. Once the values are entered, the program prints the full scoring matrix, the final alignment score, and every optimal alignment it found.

Structure

Under the hood, the code is organized into small functions rather than one long block. Input validation is handled separately from matrix building, matrix building is separate from printing, and the traceback logic is its own self contained piece. This keeps each part easy to follow and easy to test on its own.

Performance

In terms of performance, both the time and the memory the algorithm uses grow with the size of the two sequences, specifically, with the product of their lengths. This is standard for this kind of dynamic programming approach and is expected, not a limitation of the implementation. The one thing worth keeping in mind is that sequences with many ties in their scoring matrix can produce a large number of optimal alignments, so very long or highly repetitive sequences may return more results than expected. The program also only works with standard DNA letters and doesn't currently support ambiguity codes like N or R.