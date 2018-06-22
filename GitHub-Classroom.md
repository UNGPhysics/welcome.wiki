[GitHub Classroom](https://classroom.github.com) can be used to easily create private repositories for each student in a class where they can then submit assignments electronically. However, one annoying feature is that to add any additional administrators to a classroom (such as a TA), that person must first be an Owner of the UNGPhysics organization. Please remember the policy that students should not be made into organization members (let alone owners). Some solutions are provide below.

The TA and faculty member can meet periodically to download assignments and upload grades using variations of the scripts below:
```
#!/bin/csh -f

setenv labNo "01"

git config --global credential.helper 'cache --timeout=180' # remember username/password for 3 minutes (https://git-scm.com/docs/git-credential-cache)

foreach s ("username1" "username2" "username3")
  git clone --depth=1 https://github.com/UNGPhysics/lab"$labNo"-"$s".git
end

git credential-cache exit # forget username/password
```

```
#!/bin/csh -f

setenv labNo "01"

git config --global credential.helper 'cache --timeout=180' # remember username/password for 3 minutes (https://git-scm.com/docs/git-credential-cache)

foreach s ("username1" "username2" "username3")

  if(-e lab"$labNo"-"$s") then
    echo $s
    cd lab"$labNo"-"$s"
    git add -A
    git commit -m "Uploaded comments and grade"
    git push
    cd ..
    echo ""
  else
    echo "$s does not exist"
  endif

end

git credential-cache exit # forget username/password
```

TAs can be added as "collaborators" to the students' (private) repositories but this has to be done manually through the web interface. A possible (untested) work-around is to do:
```
curl -i -u "my_user_name:my_password" -X PUT -d '' 'https://api.github.com/repos/my_gh_userid/my_repo/collaborators/my_collaborator_id'
```