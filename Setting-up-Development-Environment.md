# Setting Up
- Download and install [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Extract the quizapp_vagrant.zip file
- In the terminal, `cd` to the extracted zip directory (it should contain a file named `Vagrantfile`)
- Run `vagrant up` to create the machine, and install some of the necessary software in it (after the first time, this will simply boot the virtual machine)
- Run `vagrant ssh` to SSH into the virtual machine

After running "vagrant up" and "vagrant ssh", copy and paste the following commands (while SSH'd in to the virtual machine).
(I was having issues trying to automate these with a Vagrant shell provisioning script, which would be better than this)

	sudo apt-get -y install libgmp3-dev
	gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
	\curl -sSL https://get.rvm.io | bash -s stable --ruby
	source /home/vagrant/.rvm/scripts/rvm
	echo "gem: --no-ri --no-rdoc" > ~/.gemrc
	sudo service postgresql initdb
	sudo service postgresql start
	sudo -u postgres createuser vagrant -s
	git clone https://github.com/BYU-Open-Analytics/BYUOpenAssessments /home/vagrant/BYUOpenAssessments
	cp /vagrant/dotenv /home/vagrant/BYUOpenAssessments/.env
	cp /vagrant/secrets.yml /home/vagrant/BYUOpenAssessments/config/secrets.yml
	cp /vagrant/database.yml /home/vagrant/BYUOpenAssessments/config/database.yml
	cd BYUOpenAssessments/
	rvm install ruby-2.2.2
	gem install bundler
	cd && mkdir .node_modules_global
	npm config set prefix=$HOME/.node_modules_global
	echo 'export PATH="$HOME/.node_modules_global/bin:$PATH"' >> ~/.bashrc
	cd /home/vagrant/BYUOpenAssessments/client
	npm install
	npm install bluebird@^2.9.34
	cd
	cd BYUOpenAssessments/
	source /home/vagrant/.rvm/scripts/rvm
	gem install bundler
	bundle install
	npm install -g webpack
	echo 'export PATH="$HOME/.node_modules_global/bin:$PATH"' >> ~/.bashrc
	source ~/.bashrc
	bundle exec rake db:setup
	./update_js.sh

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
		○ Consumer key: byuopenassessments
		○ Shared secret: d9d728a27969baea23d57811f83efa9d6a7dbc98bff1b4c0ba8ae6de35a95c5fdce88c69361526a1e0841842d632f27e430457e8b1592b39fa1b5db8039c1f9b

## Development
- Application files (this repository) are at /home/vagrant/BYUOpenAssessments
- After making changes to the JavaScript, run `/home/vagrant/BYUOpenAssessments/update_js.sh`, which will recompile the JS with Webpack, push the updated JS through the rails assets pipeline, and start the rails server