 

Next Greater Element
 Given an array, print the Next Greater Element (NGE) for every element. The Next greater Element for an element x is the first greater element on the right side of x in array. Elements for which no greater element exist, consider next greater element as -1.

Examples:

For any array, rightmost element always has next greater element as -1.
For an array which is sorted in decreasing order, all elements have next greater element as -1.
For the input array [4, 5, 2, 25}, the next greater elements for each element are as follows.
Element       NGE
   4      -->   5
   5      -->   25
   2      -->   25
   25     -->   -1

Find the longest common substring in two  strings
https://www.youtube.com/watch?v=Lj90FqNCIJE&feature=emb_logo

https://www.geeksforgeeks.org/window-sliding-technique/
https://www.geeksforgeeks.org/next-greater-element/?ref=lbp
https://www.youtube.com/watch?v=MK-NZ4hN7rs  , https://stackoverflow.com/questions/8269916/what-is-sliding-window-algorithm-examples

#longestDistinctSubString
static String longestDistinctSubString(String s) {
	Map<Character, Integer /* pos */ > map = new HashMap<>();
	String best = s.substring(0, 1); // first char so we don't have to worry about null
	int start = 0;
	int i = 0;

	while (i<s.length()) {
		Integer pos = map.get(s.charAt(i));
		if (pos == null) // distinct char
		{
			map.put(s.charAt(i), i);
			i++;
		} else // duplicate char
		{
			if (i - start > best.length()) {
				best = s.substring(start, i);
			}
			start = pos + 1;
			map.clear(); // reset
			i = start; // jump back to the char in front of the duplicate char
		}
	}
	if (i - start > best.length()) {
		best = s.substring(start, i);
	}

	return best;
}
def lengthOfLongestSubstring(s) :
        d = set()
        l = r = res = 0
      
        n = len(s)
        
        while l < n and r < n :
            if s[r] not in d:
                d.add(s[r])
                r += 1
                res = max(res, r-l)
            else :
                d.remove(s[l])
                l += 1
        
        return res


