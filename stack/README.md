# Stack

| Problem | Where I got stuck | Approach | Re-solved |
| --- | --- | --- | --- |
| [227 Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) | Skipping spaces, and the condition for the last character | Skip spaces. Apply the previous operator when you reach a new operator or `i == len(s) - 1`. Push signed numbers, apply `*` and `/` to the top, sum at the end. | [ ] |
| [224 Basic Calculator](https://leetcode.com/problems/basic-calculator/) | What to do at `(` and `)` | On `(` push result and sign, then reset both. On `)` compute `prev_result + prev_sign * result`. At the end add `sign * num`. | [ ] |
| [735 Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) | Deciding whether the current asteroid survives | While it moves left and the top moves right: pop smaller tops; equal size destroys both. Append only if it survives the whole loop. | [ ] |
| [1249 Minimum Remove to Make Valid Parentheses](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/) | Forgot to reverse the stack in the second pass, then the result | Pass 1 skips unmatched `)`; pass 2 goes backwards skipping extra `(`; reverse the result | [ ] |
