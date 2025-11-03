Wiki CI/CD:
![Pasted image 20251102204613.png](wiki/wiki_images/Pasted%20image%2020251102204613.png)
mermaid diagram:
sequenceDiagram
    participant User
    participant Script as commit_city_wiki.sh
    participant Python as convert_wiki_content.py
    participant WikiRepo as citydocs-wiki.wiki

    User->>Script: ./commit_city_wiki.sh msg='Update docs'
    Script->>Script: Parse arguments (msg, branch)
    Script->>Script: Validate requirements
    Note over Script: Check script exists<br/>Check wiki repo exists<br/>Check msg provided
    
    Script->>Python: Execute conversion script
    Python->>Python: Convert wikidraft/ files
    Python->>WikiRepo: Write converted files
    Python->>WikiRepo: Copy referenced images
    Python-->>Script: Exit code 0 (success)
    
    Script->>WikiRepo: cd to wiki directory
    Script->>WikiRepo: git checkout branch (if specified)
    Script->>WikiRepo: git add -A
    Script->>WikiRepo: git commit -m "msg"
    Script->>WikiRepo: git push origin HEAD
    WikiRepo-->>Script: Push successful
    
    Script-->>User: Success message
    
    Note over User,WikiRepo: Error Path
    alt Conversion fails
        Python-->>Script: Exit code 1
        Script-->>User: Error + check log file
    else Push fails
        WikiRepo-->>Script: Push rejected
        Script-->>User: Error + pull/rebase instructions
    end