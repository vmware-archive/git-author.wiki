Here is a short instruction for Ubuntu:

```
# dependency
sudo apt install pkg-config

# build
git clone https://github.com/kejadlen/git-together.git
cd git-together/

sudo apt-get install curl
curl https://sh.rustup.rs -sSf | sh

# due to old dependency, we need to rollback to an older version of the rust
source $HOME/.cargo/env
rustup default nightly-2017-12-31

sudo apt-get install libssl-dev
cargo build
```

You can adapt it to other linux flavors.