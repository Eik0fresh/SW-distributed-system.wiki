## What Framework do we use?

## Requirements
Login, Settings, QR-Code reader, PDF-converter, Security (JWT, Encryption, etc.), Informations about house doctor and hospital 

# Patient
```flow
st=>start: Start
op=>operation: Your Operation
cond=>condition: Yes or No?
e=>end

st->op->cond
cond(yes)->e
cond(no)->op
​```

# Doctor

# CMS