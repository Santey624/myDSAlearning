class Solution:
    def isValid(self, s: str) -> bool:
        library = {
            ")":"(",
            "}":"{",
            "]":"["
        }
        stack = []
        for char in s:
            if char in library:
                if stack and stack[-1] == library[char]:
                    stack.pop()
                else:  
                    return False    
            else:
                stack.append(char)
        return not stack


The time complexity is o(n) because you visit each character once, and stack operations take O(1) amortized time.

The space complexity is also o(n) because 

Every character is pushed onto the stack, and nothing is popped.
- 5 characters → 5 stack elements
- 100 characters → 100 stack elements
- n characters → n stack elements
Memory grows linearly with input size, hence O(n).