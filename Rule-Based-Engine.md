# Overview 
A graph-based optimization program that pareses and applies rules to sequences of tokens based on provided metrics with detecting and avoiding circular replacement rules. This is the rule based engine (RBE) but using graph data structure for faster and better optimization. 

Performs a hill climbing optimization that is either minimize or maximize the algorithm on a given input string using the rule database with runtime metrics as a heuristic. This is will build a large graph data structure from the database to quickly apply replacement to a given string rather than brute forcing the entire database. It will also accept some special regular expression syntax to make the implementation of the manual rule easier. 

# Difference 
1. Construct a graph to represent the entire database 
2. Allow matching against the entire database at the same time with better time complexity 
3. Applies optimal replacements based on performance metrics 
4. Prevent circular rule 
5. Type Awareness 

# Implementation 
    Need to know the types of input variables for each rule
    Parse Given Databases
        Accept databases as args
        Open each database
        Add each clause one-by-one
            Make sure to prevent circular rules
            For each clause smaller than its replacement, see if it matches with any tokens of the replacement
                If there is a match, ignore this clause
        Accept list of tokens as input to optimize
    Optimization
        Given a list of tokens as input,
        Starting at each token of the input,
        Follow down the tree as far as possible, consuming as many tokens as possible
        Once out of matches or reaching the end of the input string, see if there is a replacement at the current node
            While there is no replacement at the current node, go back up the graph by 1 node
            If you reach the head of the tree and there is no replacement, continue to the next starting point
            If there is ever a replacement, replace the matched tokens with the replacement and move the starting index to after the replacement's end
        If there were any replacements made in the list, rerun through the list again (back to step 2)


# Example
#1 * #2 + #3 * #2 -> ( #1 + #3 ) * #2
#1 * #2 -> 4 
![Selection_022](https://github.com/user-attachments/assets/e35b6882-4458-44e2-863c-37d51da180e2)


# Rule Database 
`"@0 : #16 = #2$1 == 0 ; #19(long = 1 ; if ( #16 ) { #19(long = 0 ; } else { } #17 = #19(long ; #18 = #15(int = #17 ; if ( #15(int ) { #3(int = #2$1 ; #2$1 = #1$0 % #2$1 ; #1$0 = #3(int ; goto @0 ; } else { } @1 : #9(int = #1$0 ; return #9(int ;"~0:0.0000000000:0.0000144000;`
