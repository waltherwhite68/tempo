-GÜNCELLEME-
sudo apt update && sudo apt -y upgrade
sudo apt install -y curl screen iptables build-essential git wget lz4 jq make gcc nano openssl \
automake autoconf htop nvme-cli pkg-config libssl-dev libleveldb-dev \
tar clang bsdmainutils ncdu unzip ca-certificates net-tools iputils-ping

RUST
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

TEMPO KUR
cargo install --git https://github.com/tempoxyz/tempo.git tempo --root /usr/local --force

KEY
mkdir -p $HOME/tempo/keys

export PATH=/usr/local/bin:$PATH
hash -r
which tempo

tempo consensus generate-private-key --output $HOME/tempo/keys/signing.key

SNAPSHOT
screen -S tempo

mkdir -p $HOME/tempo/data
tempo download --datadir /root/tempo/data

BAŞLATMA
tempo node --datadir /root/tempo/data \
  --chain testnet \
  --port 30303 \
  --discovery.addr 0.0.0.0 \
  --discovery.port 30303 \
  --consensus.signing-key /root/tempo/keys/signing.key \
  --consensus.fee-recipient <cuzdan_adresi>

  
