คำสั่ง Download NVM

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash`

วิธีสร้างไฟล์  .zshrc
1. ไปที่ path ของเครื่อง ด้วยคำสั่ง
     `cd ~`

2. สร้างไฟล์  .zshrc ด้วยคำสั่ง
   ` touch .zshrc`

คำสั่งที่ใช้เพื่อให้เรียก program NVM จากที่ไหนก็ได้

`export NVM_DIR="$HOME/.nvm"`
`[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm`
`[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"`

คำสั่งติดตั้ง Node ด้วย NVM

`nvm install node`

คำสั่งติดตั้ง Node version อื่นๆ

`nvm install 16 `
(สามารถเปลี่ยนเป็นเลขที่ต้องการได้เลย)

คำสั่งกำหนด version Node ที่จะใช้

`nvm use 16 `
(สามารถเปลี่ยนเป็นเลขที่ต้องการได้เลย)