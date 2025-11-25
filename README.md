# Installation ansible

sudo apt-get install python3-full python3-venv
python3 -m venv myenv
source myenv/bin/activate
pip install somepackage
apt install ansible
sudo apt install ansible
ansible --version

## git 

echo "# ansible" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/mtoungara/ansible.git
git push -u origin main

## ssh

1. Vérifier si une clé SSH existe

ls -al ~/.ssh

2. Générer une clé SSH (si nécessaire)

ssh-keygen -t ed25519 -C "votre_email@example.com"


3. Ajouter la clé SSH à l’agent


eval "$(ssh-agent -s)"

ssh-add ~/.ssh/id_ed25519

4. Ajouter la clé publique à GitHub

cat ~/.ssh/id_ed25519.pub

Allez sur GitHub → Settings → SSH and GPG keys → New SSH key.

ssh -T git@github.com

Hi username! You've successfully authenticated, but GitHub does not provide shell access.

## git config 
git config --global credential.helper cache
git credential-manager configure
ssh-keygen -t ed25519 -C "mtoungara"
ls -lrta ~/.ssh/
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
git remote set-url origin
git remote set-url origin git@github.com:/mtoungara/ansible-1.git
ssh -T git@github.com
git push -u origin main
