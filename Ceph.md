# Install

## Mac

```bash
git clone git@github.com:ceph/ceph.git
cd ceph
./autogen.sh
pip install sphinx
brew install snappy
brew install leveldb
brew install ossp-uuid
brew install nss
brew install fcgi
# install newest version of https://github.com/fuse4x/fuse4x/downloads
brew install gperftools
brew install libatomic_ops
# impossible to find libaio for mac os x
```