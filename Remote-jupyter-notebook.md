    1.` ssh -L 8001:localhost:8888 yfreund@muralis.dk.ucsd.edu`
    1. That will put you on muralis, then source that virtualenv
    1. `source /usr/local/share/pipeline/bin/activate`
    1. `jupyter notebook`
    1. Take note of the token in the stdout that command gives you
    1. open up your macs browser to http://localhost:8001
    it will ask you for that token, paste it in and you should be in the jupyter notebook that is accessing muralis