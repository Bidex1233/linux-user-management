# Add and manage users with Linux commands

## Project description

In this Google Cybersecurity course lab, I used Linux commands with `sudo` to add a user, set their groups and file ownership, and then remove them. `sudo` temporarily gives an authorized user elevated (administrator) privileges. Managing accounts this way ensures that only the right people have access to a system.

## 1. Add a new user

```bash
sudo adduser researcher9
```

This created the account `researcher9`, its own group and its home directory, then asked for a password and user details.

![1-add-user](images/1-add-user.png)

## 2. Set the primary group and file ownership

```bash
sudo usermod -g research_team researcher9
sudo chown researcher9 /home/researcher2/projects/project_r.txt
```

`usermod -g` changes a user's primary group, here to `research_team`. `chown` changes the owner of a file, so `researcher9` became the owner of `project_r.txt`.

My first `chown` attempt failed with `No such file or directory` because I left `projects/` out of the path. I fixed the path and ran it again.

![2-group-owner](images/2-group-owner.png)

## 3. Add a secondary group

```bash
sudo usermod -a -G sales_team researcher9
```

`-G` sets supplementary (secondary) groups, and `-a` appends to them instead of replacing the existing ones.

I first typed `-G -a`, which failed with `group '-a' does not exist`, because the group name must come directly after `-G`.

![3-secondary-group](images/3-secondary-group.png)

## 4. Delete the user and the leftover group

```bash
sudo userdel researcher9
sudo groupdel researcher9
```

`userdel` removed the account. It reported that the `researcher9` group was not removed because it was no longer the user's primary group, so I deleted it with `groupdel`.

![4-delete-user](images/4-delete-user.png)

## Summary

I practised the account lifecycle: creating a user, assigning access through groups and ownership, and removing the account when it is no longer needed. Removing unused accounts and groups reduces the risk of unauthorized access.
