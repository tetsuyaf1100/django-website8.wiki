* get mokokai.vim
```
mkdir -p ~/.vim/colors; cd ~/.vim; \
git clone https://github.com/tomasr/molokai; \
cp -r molokai/colors/molokai.vim ./colors/
```

* ~/.vimrc  (sample)
```
set fenc=utf-8
set nobackup
set noswapfile
set autoread
set hidden
set showcmd

set number
set virtualedit=onemore
set smartindent
set visualbell
set showmatch
set laststatus=2
set wildmode=list:longest

nnoremap j gj
nnoremap k gk
syntax enable

set expandtab
set tabstop=4
set shiftwidth=4

set ignorecase
set smartcase
set incsearch
set wrapscan
set hlsearch
nmap <Esc><Esc> :nohlsearch<CR><Esc>

syntax on
colorscheme molokai
set t_Co=256

autocmd FileType python setl autoindent
autocmd FileType python setl smartindent cinwords=if,elif,else,for,while,try,except,finally,def,class
autocmd FileType python setl tabstop=8 expandtab shiftwidth=4 softtabstop=4
```

* vim .gitconfig
```
[user]
        email = you@example.com
        name = Your Name
[core]
        editor = vim -c \"set fenc=utf-8\"
[credential]
        helper = store
```

* django  
```
django-admin startproject pj_form  
cd pj_form
python manage.py startapp text_edit
```

* vim .giignore  
```
*.log
*.pyc
__pycache__
db-volumes/
db.sqlite3
staticfiles
```

* git  
```
echo "# pj_form" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/tetsuyaf1100/django-website8.git
git push -u origin main
```



