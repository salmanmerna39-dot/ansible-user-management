# Ansible User Management Project

## Project Overview
This project uses Ansible to automate the creation of users and groups securely on a Linux server. 

## Tasks Accomplished
1. Created a user group named `developers`.
2. Created a user named `devuser`.
3. Assigned `/bin/bash` as the default shell for the user.
4. Safely appended the user to the `developers` group.

## How to Run
To run this playbook, use the following command:
`ansible-playbook user-mangment.yml`

## Testing
To verify the user creation, run:
`id devuser`
