##TODO:  Write full instructions with code examples for integrating into Jenkins. ##

#### 1: Configure Jenkins to switch Vagrant for Xenserver in .kitchen.yml."

Users want to be able to run test kitchen direct on their development machines using Vagrant.  However, I need to run it on Xenserver via Jenkins.  I can't check in a modified .kitchen.yml as that would cause unnecessary work for my developers.  Instead, I used wrote a script that lives on the Jenkins server and alters the .kitchen.yml, Gemfile, and chef.json files before running Test Kitchen, then reverts the changes immediately afterward.

I haven't placed this script in a repo of its own at this point.  [For now, you can find it here](https://github.com/kaizoku0506/kitchen-xenserver/wiki/Jenkins-Prep-Script).  This script accepts 2 arguments.  The first (mandatory) is the Jenkins job name (this is used to identify the workspace directory, so it must match the name structure for the workspace directory).  The second (optional) is "revert".  This command reverts all files to their original state.

#### 2: Configure Jenkins to run the kitchen_prep.sh script (from step 1).

To do this, go to your Jenkins job, click on "Configuration", scroll down to the "Build" section, and enter the following into the "Execute Shell" section:  `${PATH_TO}/kitchen_prep.sh ${JENKINS_JOB_NAME}`.

#### 3: Configure .kitchen.yml to include a "xenserver" suite.

This should be a clone of your existing suite (default, server, etc.).  The primary differences will be the name, recipe, and sudo sections.

**Name section**  Spaces are critical here.  If you accidentally have 1 space too many or too few, this file will not be recognized as a yaml.
```yml
  - name: xenserver
```

**Recipe section**
```yml
    run_list:
    - recipe[my-cookbook::xenserver]
```

**Sudo section**
```yml
      authorization:
        sudo:
          groups:
            - "my_admins"
            - "my_users"
          users: 
            - "kitchenci"
          passwordless: true
```

#### 4: Create a new recipe in your "recipes" directory for xenserver.

Your xenserver suite will need a related recipe.  Assuming you want it to be the same as your default / vagrant cookbook, you can simply clone that recipe.

```bash
cp ./recipes/default.rb ./recipes/xenserver.rb
```

Then modify your new recipe's name to reflect this change.

```ruby
#
# Cookbook Name:: my-cookbook
# Recipe:: xenserver
```

#### 5: Create a test directory for xenserver.

Now, you will also need to create a test directory for your xenserver suite.  Assuming you want the same tests that would run in default (or server, vagrant, or any other suite), you can simply run:

```bash
cp -R ./test/integration/default ./test/integration/xenserver
```

This will clone the tests from your default suite over to the new xenserver suite.  If you have renamed your default suite, change the command above to reflect this change.

#### 6: Configure Jenkins to run Test Kitchen.  

To do this, go to your Jenkins job, click on "Configuration", scroll down to the "Build" section, and enter the following into the "Execute Shell" section under your command from Step 2:

```bash
kitchen verify
kitchen destroy
```

#### 7: Configure Jenkins to clean up your Git repo.  

To do this, go to your Jenkins job, click on "Configuration", scroll down to the "Build" section, and enter the following into the "Execute Shell" section under your command from Step 3:  `${PATH_TO}/kitchen_prep.sh ${JENKINS_JOB_NAME} revert`