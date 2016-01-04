# Setting Up
- Download and install [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Extract the quizapp_vagrant.zip file
- In the terminal, `cd` to the extracted zip directory (it should contain a file named `Vagrantfile`)
- Run `vagrant up` to create the machine, and install some of the necessary software in it (after the first time, this will simply boot the virtual machine)
- Run `vagrant ssh` to SSH into the virtual machine

After running "vagrant up" and "vagrant ssh", execute:
	source /vagrant/2-setup.sh

### Then to start the server again, run
`cd /home/vagrant/BYUOpenAssessments` and 
`bundle exec rails s`

## Test it!
	• Map (in /etc/hosts for linux/unix) the default IP address, 192.168.33.102, to quizapp.site
	• Then go to http://quizapp.site:8080/ in browser
	• Click "Sign In" at top
		○ Email: admin@example.com
		○ Password: "changeme", no quotes
	• Click "Assessments" at top
	• Scroll down, click "Create an Assessment"
	• Enter a title such as "Test"
	• For "Select QTI file to upload", choose the "Example Assessment.xml" from the folder with the Vagrantfile
	• Knock on wood. The assessment loads.

## Example LTI launch:
	• Go to http://ltiapps.net/test/tc.php
	• Change the fields in "Registration settings" to match:
		○ Launch URL: http://quizapp.site:8080/assessments/lti?custom_assessment_id=1
			○ Change the parameter to match the ID of the uploaded assessment you want to launch
		○ Consumer key: {from config file}
		○ Shared secret: {from config file}

## Development
- Application files (this repository) are at /home/vagrant/BYUOpenAssessments
- After making changes to the JavaScript, run `/home/vagrant/BYUOpenAssessments/update_js.sh`, which will recompile the JS with Webpack, push the updated JS through the rails assets pipeline, and start the rails server