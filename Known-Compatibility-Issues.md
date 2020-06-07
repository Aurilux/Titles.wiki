I: "My title doesn't update in chat!"
S: You might have another mod that interferes with Titles. One common culprit is the FTBUtilities mod distributed with most FTB modpacks and some third-party modpacks. Fortunately, it has a config option you can disable which will fix this:  
`# Adds chat colors/rank-specific syntax.`  
`B:override_chat=true`  
Just set that value to false and it should work as expected.