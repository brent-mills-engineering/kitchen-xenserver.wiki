```bash
#!/bin/bash

##########################################
## Test Kitchen Prep Script for Jenkins ##
##########################################

# This script is runs on Jenkins as part of the build process.
# It adjusts Git repos to use kitchen-xenserver instead of kitchen-vagrant.
# This allows users to use Vagrant for Test-Kitchen runs,
# but allows Jenkins to use Xenserver.

#################################
##          FUNCTIONS:         ##
#################################

edit_chef_json() {
	cat ${jenkins_workspace}/chef.${driver}.json > ${jenkins_workspace}/chef.json

	if [[ $? -ne 0 ]]; then
		echo "Failed to modify chef.json for driver "${driver}"."
		exit 1;
	else
		echo "Chef.json modified successfully for driver "${driver}"."
	fi
}

edit_kitchen_yml() {
	cat ${jenkins_workspace}/.kitchen.${driver}.yml > ${jenkins_workspace}/.kitchen.yml

	if [[ $? -ne 0 ]]; then
		echo "Failed to modify .kitchen.yml for driver "${driver}"."
		exit 1;
	else
		echo ".kitchen.yml modified successfully for driver "${driver}"."
	fi
}

locate_files() {
	local files=( ".kitchen.yml" ".kitchen.vagrant.yml" ".kitchen.xenserver.yml" "chef.json" "chef.vagrant.json" "chef.xenserver.json" "Gemfile")
	for i in ${files[@]}; do
		if [ ! -e ${jenkins_workspace}/${i} ]; then
			echo ${i}" file not found for "${jenkins_job}".";
			echo "kitchen_prep.sh expected to find "${jenkins_workspace}"/"${i}".";
			echo "Exiting...";
			exit 1;
		else
			echo "Located "${i}" file for "${jenkins_job}".";
		fi
	done
}

verify_dependencies() {
	chef gem list | grep kitchen-xenserver;

	if [[ $? -ne 0 ]]; then
    	echo "kitchen-xenserver gem is not installed.";
    	echo "please run \"sudo chef gem install kitchen-xenserver\"";
    	exit 1;
	fi
	locate_files;
}

#################################
##         READ INPUT:         ##
#################################

expected_args=2;

if [[ $# -ne $expected_args ]]; then
	echo "kitchen_prep.sh requires 2 arguments.  The first is a Jenkins Job name.  The second is a driver."
	exit 1;
elif [[ $2 != 'xenserver' ]] && [[ $2 != 'vagrant' ]]; then
	echo "Supported drivers are vagrant and xenserver."
	exit 1;
else
	jenkins_job=$1;
	driver=${2};
	jenkins_workspace=/var/lib/jenkins/jobs/${jenkins_job}/workspace;
	
	verify_dependencies;
fi

#################################
##    LOCATE AND EDIT FILES:   ##
#################################

edit_chef_json;

edit_kitchen_yml;

```