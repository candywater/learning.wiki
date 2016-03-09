xclip -selection clipboard -i $1

cat [filename] | pbcopy

vim /etc/bashrc

>>
alias pbcopy='xsel --clipboard --input'
alias pbpaste='xsel --clipboard --output'