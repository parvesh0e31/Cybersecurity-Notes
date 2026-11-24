
# **LeetCode 3 — Key Notes**

- **`st.find('x') == st.end()`** ka matlab hai: _"Dhoondhte-dhoondhte set ke aakhir (`end`) tak pahunch gaye, par `'x'` **nahi mila**."_
- **`st.find('x') != st.end()`** ka matlab hai: _"Set ke aakhir (`end`) tak pahunchne se pehle hi `'x'` **mil gaya**."_

**Problem: Longest Substring Without Repeating Characters**

### **1. Concepts learned**

- **Sliding Window:** Maintain a portion (window) of the string.
    
- **Two pointers:** `left` and `right` control the window boundaries.
    
- **Set (**`set<char>`**):** Stores unique characters in the current window.
    

### **2. Pointer rules**

|Pointer|Purpose|
|---|---|
|`left`|Starting position of the current window|
|`right`|Explores the string, one character at a time|

- `right` moves forward through the `for` loop.
    
- `left` moves forward when a duplicate is detected.
    
- Both pointers move only forward.
    

### **3. Important set functions**

|Code|Purpose|
|---|---|
|`st.insert(ch)`|Insert a character|
|`st.erase(ch)`|Remove a character|
|`st.find(ch)`|Search for a character|
|`st.end()`|Special iterator marking the position past the last element|
|`st.find(ch) != st.end()`|Character exists in the set|

### **4. Core logic to remember**

```
while (st.find(s[right]) != st.end()) {
    st.erase(s[left]);
    left++;
}

st.insert(s[right]);

int length = right - left + 1;
maxLength = max(maxLength, length);
```

**If duplicate → shrink window from left. If unique → insert and calculate length.**

### **5. Formula**

\[ \text{Window length} = right - left + 1 \]

+1 is necessary because both left and right positions are included.

### **6. Complexity**

|Complexity|Value|Reason|
|---|---|---|
|**Time**|O(n)|Each pointer moves forward at most n times; set operations are logarithmic for `set`, so strictly this set-based solution is O(n log n).|
|**Space**|O(min(n, σ))|Stores unique characters in the window (σ = character set size).|

**Correction:** With `std::set`, insert/find/erase by key are generally O(log σ), so the actual time complexity of this solution is **O(n log σ)**, not O(n). For the bounded ASCII character set, σ is bounded, so it behaves effectively as O(n).

### **7. Pattern to recognize in future questions**

When a question asks for:

- Longest/shortest substring
    
- Contiguous portion of an array/string
    
- Conditions that must remain true inside a range
    

**Think about Sliding Window.**

These are the key notes worth keeping in your DSA notebook.