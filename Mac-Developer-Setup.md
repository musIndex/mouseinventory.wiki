Install `brew`

```
brew cask install adoptopenjdk/openjdk/adoptopenjdk8
brew install tomcat

brew cask install eclipse-jee

brew install python-yq

//The following might be required if you don't have a sample database, but the demo database is included in the repository.
//gem install standalone_migrations rake mysql2 activerecord-mysql2-adapter

brew install mariadb
//mysql install might interfere with mariadb install, read output when installing
brew tap homebrew/cask-versions
brew update
brew tap caskroom/cask

mysql_install_db --verbose --user= --basedir="$(brew --prefix mariadb)" --datadir=/usr/local/var/mysql --tmpdir=/tmp

alias tomcat-dir="code --new-window `brew --prefix tomcat`/libexec"
alias user-mvn="code --new-window ~/.m2/"

echo 'ft_min_word_len=2\nft_stopword_file=""' >> /usr/local/etc/my.cnf

```