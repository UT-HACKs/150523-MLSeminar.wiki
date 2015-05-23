### Mac の場合

* python 使うのは初めてというかた

http://continuum.io/downloads から anaconda を install してください

* pyenv を用いる場合

```
pyenv install anaconda-2.0.1
```

* pip を用いる場合

```
pip install numpy matplotlib scikit-learn pandas ipython[all]
```

* Vagrant / Virtual box を用いる場合

```
git clone https://github.com/UT-HACKs/150523-MLSeminar.git
vagrant up # VM 上に anaconda が自動で install されます
vagrant ssh
```
ipython notebook を用いるときは以下のようにしてください
```
ipython notebook --ip=0.0.0.0 # 127.0.0.1:8888 で開きます
```

### Windows の場合

[http://continuum.io/downloads#all](http://continuum.io/downloads#all) から installer を download して
install してください
