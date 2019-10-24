ssh-keygen -o -t rsa -b 4096 -C "emeraljbk@gmail.com"

ssh -T git@10.57.241.229

git clone git@10.57.241.229:hochiang/k8s-backend.git

sudo yum install epel-release

sudo yum install python34

vi ~/.bashrc
alias python="/usr/bin/python3.4"
source ~/.bashrc

python -m venv venv

source venv/bin/activate

sudo pip --proxy=http://10.57.185.21:808  install -r requirements.txt

flask run --host 0.0.0.0 --port 9876