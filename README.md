COMMANDS
sudo apt update && sudo apt upgrade -y


curl -sSL https://raw.githubusercontent.com/soundnesslabs/soundness-layer/main/soundnessup/install | bash


source ~/.bashrc

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs/ | sh

source $HOME/.cargo/env

soundnessup install


soundness-cli generate-key --name my-key
