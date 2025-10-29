install wsl
sudo apt install wsl
-> wsl --list --online
[ need to see:
NAME            FRIENDLY NAME
Ubuntu          Ubuntu
Debian          Debian GNU/Linux
kali-linux      Kali Linux
openSUSE-42     openSUSE Leap 42
]
-> wsl --install -d Ubuntu
-> wsl --set-default-version 2 (optional)
-> wsl -d Ubuntu( run in powershell to check)



open ubuntu terminal 1:
install:
->  sudo apt update && sudo apt upgrade -y
->  sudo apt install -y python3 python3-pip ansible
-> ansible --version
main:
-> cd /mnt/c/Users/keert
-> cd /mnt/d/task-graphql-api
-> ls
-> npm install (for package,json)
[ if mongodb not working
1.
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse
2.	sudo apt update
3.	sudo apt install -y mongodb-org
yet mongodb not founf then:
4.	sudo systemctl start mongod
5.	sudo systemctl status mongod
6.	sudo systemctl enable mongod
Created symlink /etc/systemd/system/multi-user.target.wants/mongod.service → /usr/lib/systemd/system/mongod.service.
]

-> node server.js [ if not installed:  sudo apt install nodejs]


again write the above command
[ output : Server running on port 4000
MongoDB connected]

DON'T CLOSE THE ABOVE TERMINAL THEN OPEN ANOTHER UBUNTU TERMINAL AS THE FIRST TEMINAL WORKS AS A API



open ubuntu terminal 2:

set path

-> curl http://localhost:4000/graphql
o/p: {"errors":[{"message":"Must provide query string."}]}


-> create

curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"mutation { createTask(input: { title: \"Finish Ansible Setup\", description: \"Deploy API with Ansible\", dueDate: \"2025-10-10\" }) { id title description status dueDate createdAt updatedAt } }"}'



-> get all tasks

curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ tasks { id title description status dueDate createdAt updatedAt } }"}'


-> update task

curl -X POST http://localhost:4000/graphql \
-H "Content-Type: application/json" \
  -d '{"query":"mutation { updateTask(id: \"<TASK_ID>\", input: { title: \"Updated Title\", status: IN_PROGRESS }) { id title status updatedAt } }"}'


->Task Status

curl -X POST http://localhost:4000/graphql \
-H "Content-Type: application/json" \
  -d '{"query":"mutation { changeStatus(id: \"<TASK_ID>\", status: DONE) { id title status } }"}'



->delete task

curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"mutation { deleteTask(id: \"<TASK_ID>\") }"}'