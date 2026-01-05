# Passo a Passo para Instalar o Warsaw no Fedora 43

## 1. Atualize o sistema:

```bash
sudo dnf update -y
```

## 2. Baixe o pacote presente no repositório ou via link direto no site: .rpm

## 3. Instale o pacote:

```bash
sudo rpm -ivh --nodigest --nofiledigest /caminho/do/arquivo/warsaw_setup_64.rpm
```

## 4. Verifique a instalação:

```bash
ps -ef | grep warsaw
```

Deverá aparecer algo como:
```text
root        1835       1  0 09:56 ?        00:00:00 /usr/local/bin/warsaw/core
user        2612       1  0 09:56 ?        00:00:00 /usr/local/bin/warsaw/core
user        7220    7181  0 10:07 pts/1    00:00:00 grep --color=auto warsaw
```

## 5. Habilite e inicie o serviço Warsaw:

```bash
sudo systemctl enable warsaw.service
sudo systemctl start warsaw.service
```
## 6. Instale o execstack:

```bash
sudo dnf install execstack
```

## 7. Execute os comandos abaixo em ordem:

```bash
sudo execstack -s /usr/local/bin/warsaw/core

sudo systemctl restart warsaw.service

sudo chattr +i /usr/local/bin/warsaw/core

sudo chattr +a /usr/local/bin/warsaw
```
