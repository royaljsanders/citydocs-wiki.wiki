Wiki CI/CD Updated Implementation Graph 0.9_pre: (to be released to 1.0 after battle-testing)
```mermaid
sequenceDiagram
    participant User
    participant Script as commit_city_wiki.sh
    participant Python as convert_wiki_content.py
    participant WikiRepo as citydocs-wiki.wiki

    User->>Script: ./commit_city_wiki.sh [msg='Update docs']<br/>[branch=dev1]
    Note over User,Script: msg is optional<br/>defaults to "Update wiki content"
    
    Script->>Script: Parse arguments (msg, branch)
    Script->>Script: Validate requirements
    Note over Script: Check script exists & is executable<br/>Check wiki repo exists & is git repo<br/>Set default msg if not provided
    
    Script->>Python: Execute conversion script
    Python->>Python: Convert wikidraft/ files
    Python->>WikiRepo: Write converted files to wiki/
    Python->>WikiRepo: Copy referenced images to wiki/wiki_images/
    Python-->>Script: Exit code 0 (success)
    Script->>Script: Display last 5 log entries
    
    Script->>WikiRepo: cd to wiki directory
    
    alt Branch specified
        Script->>WikiRepo: git checkout branch<br/>(create if doesn't exist)
    end
    
    alt Uncommitted changes exist
        Script->>WikiRepo: git add -A
        Script->>WikiRepo: git commit -m "msg"
    else No uncommitted changes
        Script->>WikiRepo: git fetch origin
        Script->>Script: Check for unpushed commits
        alt No unpushed commits
            Script-->>User: Exit (nothing to do)
        end
    end
    
    Script->>Script: Generate push command
    Script-->>User: Print formatted push command<br/>cd /path/to/wiki && git push origin current_branch
    Note over User: User runs command manually<br/>with SSH authentication
    
    Script-->>User: "Wiki conversion and commit complete!"
    
    Note over User,WikiRepo: Error Path
    alt Conversion fails
        Python-->>Script: Exit code 1
        Script-->>User: Error + check log file
    end
```
Wiki CI/CD Initial HLP version 0.1:
![Pasted image 20251102204613.png](wiki/wiki_images/Pasted%20image%2020251102204613.png)
```mermaid
sequenceDiagram
    participant User
    participant Script as commit_city_wiki.sh
    participant Python as convert_wiki_content.py
    participant WikiRepo as citydocs-wiki.wiki

    User->>Script: ./commit_city_wiki.sh [msg='Update docs']<br/>[branch=dev1]
    Note over User,Script: msg is optional<br/>defaults to "Update wiki content"
    
    Script->>Script: Parse arguments (msg, branch)
    Script->>Script: Validate requirements
    Note over Script: Check script exists<br/>Check wiki repo exists<br/>Set default msg if not provided
    
    Script->>Python: Execute conversion script
    Python->>Python: Convert wikidraft/ files
    Python->>WikiRepo: Write converted files
    Python->>WikiRepo: Copy referenced images
    Python-->>Script: Exit code 0 (success)
    
    Script->>WikiRepo: cd to wiki directory
    Script->>WikiRepo: git checkout branch (if specified)
    
    alt Uncommitted changes exist
        Script->>WikiRepo: git add -A
        Script->>WikiRepo: git commit -m "msg"
    else No uncommitted changes
        Script->>Script: Check for unpushed commits
        alt No unpushed commits
            Script-->>User: Exit (nothing to do)
        end
    end
    
    Script->>Script: Generate push command
    Script-->>User: Print push command for manual execution<br/>cd $WIKI_ROOT && git push origin $branch
    Note over User: User runs command manually<br/>with SSH authentication
    
    Script-->>User: "Wiki conversion and commit complete!"
    
    Note over User,WikiRepo: Error Path
    alt Conversion fails
        Python-->>Script: Exit code 1
        Script-->>User: Error + check log file
    end
```


