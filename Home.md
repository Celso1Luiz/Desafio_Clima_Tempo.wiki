**Desafio.py**
# -*- coding: utf-8 -*-

#Utilizado para interagir com  API
import requests

#utilizado para Manipular os Dados JSON
import json

#Realizando a Criação da Tabela no Banco de Dados
import connection

#Utilizado para o Banco de Dados
import sqlite3

#Conexão com Banco 
conn = sqlite3.connect('climatempo.db')
cursor = conn.cursor()

id = 0
cidade = ""
estado = ""
pais = ""
dia = range(15)
Temp_Max = range(15)
Temp_Min = range(15)
    
def pegar_Dados_Cidade():
    
    cidade_Usuario = ""
    cidade_Usuario = raw_input("Entre Com o Nome da Cidade: ")
    
    #Pesquisar o Id da Cidade
    response1 = requests.get('''http://apiadvisor.climatempo.com.br/api/v1/locale/city?name='''+cidade_Usuario+'''&state=SP&token=e9b8d9b0218493cf369ff9a26b807d08''')
    data1 = json.loads(response1.content)

    for id_Cidade in data1:
        id_Cidade = id_Cidade["id"]

    response2 = requests.get('''http://apiadvisor.climatempo.com.br/api/v1/forecast/locale/'''+str(id_Cidade)+'''/days/15?token=e9b8d9b0218493cf369ff9a26b807d08''')

    data2 = json.loads(response2.content)

    id = data2.get("id")
    print "Id : " , id

    cidade = data2.get("name")
    print "Cidade : " + cidade

    estado = data2.get("state")
    print "Estado : " + estado

    pais =  data2.get("country")
    print "Pais : " + pais

    #pegando a estrutura de 1 dia de 1 ate 15
    #pegar date_br temperature max min

    i = 0
    
    for i in range(0,15):
        
        dia[i] = json.dumps(data2.get("data")[i]["date_br"])
        Temp_Max[i] = json.dumps(data2.get("data")[i]["temperature"]["max"])
        Temp_Min[i] = json.dumps(data2.get("data")[i]["temperature"]["min"])
        i += 1

    #Cadastrando no banco a cidade escolhida com suas 15 previsões
    for i in range(0,15):
        cursor.execute('''
            Insert into climatempo (id, cidade, estado, pais, data, tempMax, tempMin)
            values(?,?,?,?,?,?,?)
            ''',(id ,cidade, estado, pais, dia[i], Temp_Max[i], Temp_Min[i]))
        conn.commit();
        i += 1        
       
pegar_Dados_Cidade()
pegar_Dados_Cidade()
