## Introduction
This internal wiki article will guide Big Omics SA team members through the process of updating copyright headers in multiple R script files of the OmicsPlayground project. The files are located within multiple folders and subfolders. We will use a Bash script to automate this task, which can be run on any Unix-based system (Linux or macOS).

## Prerequisites
* A Unix-based system (Linux or macOS) with access to a terminal.
* Basic knowledge of working with terminal commands.
* Access to the OmicsPlayground project repository.

## Steps to Update Copyright Headers

### 1. Create the Bash script

Open a text editor and paste the following Bash script:
```
#!/bin/bash

# Set the current year
current_year="2023"

# Custom header to add
custom_header="##\n## This file is part of the Omics Playground project.\n## Copyright (c) 2018-${current_year} BigOmic>

# Find all R script files (with .R and .r extensions) in the current directory and its subdirectories
find . -type f \( -iname "*.R" -o -iname "*.r" \) | while read -r file; do
  # Check if the file has the copyright line
  if ! grep -qE "Copyright \(c\) 2018-([0-9]{2,4})" "$file"; then
    # If the copyright line is not found, add the custom header to the beginning of the file
    sed -i "1i $custom_header" "$file"
  else
    # If the copyright line is found, update it
    sed -i -E "s/Copyright \(c\) 2018-([0-9]{2,4}) BigOmics Analytics SA. All rights reserved./Copyright (c) 2018-${cur>  fi
done
```

Save the script as "update_copyright.sh" in the root directory of the OmicsPlayground project repository.

### 2. Give the script execute permission

Open a terminal and navigate to the root directory of the OmicsPlayground project repository. Run the following command to give the script execute permission:

```
chmod +x update_copyright.sh
```

### 3. Run the script

Execute the script by running the following command in the terminal:

```
./update_copyright.sh
```

This script will search for all R script files (*.R / *.r) in the current directory and its subdirectories, and update the copyright line as follows:

From:

`Copyright (c) 2018-20XX`

To:

`Copyright (c) 2018-2024`

If the R file does not have a copyright statement, it will automatically add it.

### 4. Commit and push the changes

After running the script, review the changes to make sure the copyright headers have been updated correctly. Once you are satisfied with the changes, commit them to the OmicsPlayground project repository and push them to the remote repository.

## Conclusion 
With this Bash script, you can easily update the copyright headers in the R script files of the OmicsPlayground project. This process can be repeated annually or whenever the copyright year needs to be updated.