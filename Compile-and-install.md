## 1. Clone the kitchen-xenserver repo to your system.

For the purposes of this example, I am using a repositories directory (called ~/repos/ ) in my home directory.
```bash
cd ~/repos
git clone https://github.com/kaizoku0506/kitchen-xenserver.git
cd kitchen-xenserver
```

## 3. Build the gem.
```bash
gem build ./kitchen-xenserver.gemspec
```

## 4. Install the gem.
```bash
sudo chef gem install --local ./kitchen-xenserver-0.2.0.gem
```