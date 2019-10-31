

**Preparation for Development Environment**

ssh-keygen -o -t rsa -b 4096 -C "emeraljbk@gmail.com"

ssh -T git@10.57.241.229

git config --global user.name "Kevin Jan"

git config --global user.email emeraldjbk@gmail.com

git commit --amend --reset-author

git clone git@10.57.241.229:hochiang/k8s-backend.git

git add

git commit

git push

**Run the Service**

python3.6 -m venv venv

source venv/bin/activate

pip freeze

sudo pip --proxy=http://10.57.185.21:808  install -r requirements.txt

export FLASK_APP=k8s_backend.py

flask run --host 0.0.0.0 --port 9876