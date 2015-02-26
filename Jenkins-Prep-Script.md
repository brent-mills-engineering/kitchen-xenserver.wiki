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
	#  Find vagrant line in Gemfile.  This should be found in authorization section.
	local vagrant_line=$(awk '$0 ~ str{print NR-1 FS b}{b=$0}' str="vagrant" ${jenkins_workspace}/chef.json | awk '{print $1;}');
	#  Correct for awk couting (awk counts from 0, but sed counts from 1).
	((vagrant_line+=1))

	#  Replace "vagrant" with "kitchenci" only on the line pulled above.
	sed -i .bak "${vagrant_line}s/vagrant/kitchenci/" ${jenkins_workspace}/chef.json

	#  Verify that the Gemfile contains "kitchenci".
	if grep -q "kitchenci" ${jenkins_workspace}/chef.json; then
		echo "Chef.json modified successfully."
	else
		echo "Failed to modify chef.json."
		exit 1;
	fi
}

edit_gemfile() {
	#  Find kitchen-vagrant line in Gemfile.
	local vagrant_line=$(awk '$0 ~ str{print NR-1 FS b}{b=$0}' str="kitchen-vagrant" ${jenkins_workspace}/Gemfile | awk '{print $1;}');
	#  Correct for awk couting (awk counts from 0, but sed counts from 1).
	((vagrant_line+=1))

	#  Replace "vagrant" with "xenserver" only on the line pulled above.
	sed -i .bak "${vagrant_line}s/vagrant/xenserver/" ${jenkins_workspace}/Gemfile

	#  Verify that the Gemfile contains "kitchen-xenserver".
	if grep -q "kitchen-xenserver" ${jenkins_workspace}/Gemfile; then
		echo "Gemfile modified successfully."
	else
		echo "Failed to modify Gemfile."
		exit 1;
	fi
}

edit_kitchen_yml() {
	local file_length=$(wc -l ${jenkins_workspace}/.kitchen.yml | awk '{print $1;}');
	local suite_location=$(awk '$0 ~ str{print NR-1 FS b}{b=$0}' str="suites:" ${jenkins_workspace}/.kitchen.yml | awk '{print $1;}');
	local suite_length=`expr ${file_length} - ${suite_location}`
	
	tail -n ${suite_length} ${jenkins_workspace}/.kitchen.yml > ${jenkins_workspace}/.kitchen.suites.yml

	cp ${jenkins_workspace}/.kitchen.yml ${jenkins_workspace}/.kitchen.yml.bak

	cat > ${jenkins_workspace}/.kitchen.yml <<'END_OF_MESSAGE'
---
driver:
  name: xenserver

provisioner:
  name: chef_solo

platforms:
  - name: centos-6.6
    driver:
      provider: xenserver

END_OF_MESSAGE

	cat ${jenkins_workspace}/.kitchen.suites.yml >> ${jenkins_workspace}/.kitchen.yml
	rm ${jenkins_workspace}/.kitchen.suites.yml

	if [ $(head -11 ${jenkins_workspace}/.kitchen.yml | grep -c "xenserver") = 2 ]; then
		echo ".kitchen.yml modified successfully.";
	else
		echo "Failed to modify .kitchen.yml.";
		exit 1;
	fi
}

locate_files() {
	local files=( ".kitchen.yml" "chef.json" "Gemfile")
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

revert_changes() {
	local files=( ".kitchen.yml" "chef.json" "Gemfile")
	for i in ${files[@]}; do
		cat ${jenkins_workspace}/${i}.bak > ${jenkins_workspace}/${i}
		rm ${jenkins_workspace}/${i}.bak
	done

	if [ -z ${jenkins_workspace}/*.bak ]; then
		echo "failed to revert changes."
		exit 1;
	else
		echo "all changes reverted."
		exit 0;
	fi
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

expected_args=1;

if [ -z ${1} ]; then
	echo "kitchen_prep.sh accepts 2 commands: the jenkins job name, and an optional \"revert\" command."
	exit 1;
elif [ $2 ]; then
	if [ $2 = 'revert' ]; then
		jenkins_job=$1;
		jenkins_workspace=${HOME}/jobs/${jenkins_job}/workspace;
		revert_changes;
	else
		echo "kitchen_prep.sh accepts 2 commands: the jenkins job name, and an optional \"revert\" command."
		exit 1;
	fi
else
	echo "finished reading input.";
fi

#################################
##   VARIABLE DECLARATIONS:    ##
#################################

jenkins_job=$1;
jenkins_workspace=${HOME}/jobs/${jenkins_job}/workspace;

#################################
##    LOCATE AND EDIT FILES:   ##
#################################

verify_dependencies;

edit_chef_json;

edit_gemfile;

edit_kitchen_yml;

```