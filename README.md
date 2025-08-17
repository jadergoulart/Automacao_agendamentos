from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.common.exceptions import NoSuchElementException, TimeoutException
from webdriver_manager.chrome import ChromeDriverManager
import time
import tkinter as tk
from tkinter import messagebox


# Configurações iniciais
url = "https://teconline.com.br/login"
usuario = "WSTRNFBN1"
senha = "5566TOR@"

# Abre navegador com ChromeDriver atualizado automaticamente

navegador = webdriver.Chrome()
navegador.get(url)


# Faz login
navegador.find_element(By.XPATH, '//*[@id="root"]/div[1]/div[3]/div[2]/div/div/form/div[1]/input').send_keys(usuario)
navegador.find_element(By.XPATH, '//*[@id="root"]/div[1]/div[3]/div[2]/div/div/form/div[2]/div/input').send_keys(senha)
navegador.find_element(By.XPATH, '//*[@id="root"]/div[1]/div[3]/div[2]/div/div/form/button').click()

print("Login realizado. Escolha manualmente o horário no navegador...")

input("Pressione ENTER quando estiver pronto para começar a tentar reservar...\n")

# Loop principal
while True:
    try:
        # Espera o botão de agendamento estar clicável
        botao = WebDriverWait(navegador, 5).until(
            EC.element_to_be_clickable((By.XPATH, '//*[@id="root"]/div[1]/div/div[3]/div[2]/div/div/div[5]/div/div[3]/div/button'))
        )
        botao.click()
        print("Tentando reservar...")

        time.sleep(1.5)  # Espera resposta do sistema

        # Verifica mensagens com a palavra 'agendamento'
        mensagens = navegador.find_elements(By.XPATH, "//*[contains(text(), 'agendamento')]")

        if any("Agendamento salvo" in m.text for m in mensagens):
            break

    except (NoSuchElementException, TimeoutException):
        # Se botão ou mensagem não aparecer, tenta fechar alerta
        try:
            fechar = WebDriverWait(navegador, 3).until(
                EC.element_to_be_clickable((By.XPATH, "//*[contains(text(),'Fechar') or contains(text(),'FECHAR')]"))
            )
            fechar.click()
            print("Botão de agendamento ainda não disponível. Tentando novamente...")
        except:
            print("Nenhum botão de fechar ou alerta visível. Aguardando...")
    
    except Exception as e:
        print(f"Erro inesperado: {e}")
        break

    time.sleep(1)  # Espera entre as tentativas

# Finaliza
navegador = navegador.find_element(By.XPATH,'/html/body/div[3]/div/div[2]/div/div/div/div/label[5]').click()

# Janela de finalização
def mostrar_mensagem():
    root = tk.Tk()
    root.withdraw()  # Oculta janela principal
    messagebox.showinfo("Agendamento", " Agendamento realizado com sucesso!\nPode fechar o navegador manualmente.")
    root.destroy()

mostrar_mensagem()
