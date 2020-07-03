Deployment process using [Dokku](http://dokku.viewdocs.io/dokku/). Also, you can find some notes about dokku [here](https://gist.github.com/p1nox/dcfe68f6dc03b691b9b17bc60a736f99).


### Pre-requisites

- Ensure you have ssh access to api instance

```
Host fabtecuida_spa_staging
  Hostname 54.160.109.108
  User ubuntu
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/id_rsa
  IdentitiesOnly yes
```

```
ssh fabtecuida_spa_staging
```

### Procedure

```
# add dokku instance as a git remote
git remote add staging dokku@54.160.109.108:fabtecuida_spa

# deploy
git push staging branch_you_want_to_deploy:master
```
