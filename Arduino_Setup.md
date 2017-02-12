

# Install Arduino IDE in Linux

## 준비사항 

### Linux

root 권한없이 OpenCR USB 포트를 Arduino IDE에서 사용할 수 있게한다.
```
wget https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCR/master/99-opencr-cdc.rules
sudo cp ./99-opencr-cdc.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```
