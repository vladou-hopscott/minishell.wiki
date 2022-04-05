# Summary

1. Input -> Command Table from Parser
2. Each element of the array = a "SimpleCommand" data structure
3. For each "SimpleCommand" -> create new process
4. Create "pipes" if neccessary to communicate output of one process to the input of the next
5. Redirect "Standard Input" + "Standard Output" + "Standard Error" if altered