# verificador-senhas-python

# Verificador de Força de Senhas em Python

Script em linha de comando (CLI) para avaliar critérios básicos de complexidade e comprimento de senhas em ambientes de teste.

## 📌 Objetivo
Verificar rapidamente se uma senha de teste atende a critérios mínimos (tamanho, letras maiúsculas/minúsculas, números e símbolos) e classificar o resultado.

## ▶️ Como executar
Certifique-se de ter o Python 3 instalado e execute no terminal:

```bash
python verificador.py

import string


def avaliar_senha(senha: str) -> dict:
    tem_tamanho = len(senha) >= 12
    tem_minuscula = any(c.islower() for c in senha)
    tem_maiuscula = any(c.isupper() for c in senha)
    tem_numero = any(c.isdigit() for c in senha)
    tem_simbolo = any(c in string.punctuation for c in senha)

    criterios_atendidos = sum([
        tem_tamanho,
        tem_minuscula,
        tem_maiuscula,
        tem_numero,
        tem_simbolo,
    ])

    if criterios_atendidos <= 2:
        classificacao = "Fraca"
    elif criterios_atendidos <= 4:
        classificacao = "Moderada"
    else:
        classificacao = "Forte"

    return {
        "tamanho_minimo_12": tem_tamanho,
        "minuscula": tem_minuscula,
        "maiuscula": tem_maiuscula,
        "numero": tem_numero,
        "simbolo": tem_simbolo,
        "pontuacao": f"{criterios_atendidos}/5",
        "classificacao": classificacao,
    }


if __name__ == "__main__":
    senha_teste = input("Digite uma senha de teste para avaliar: ")
    resultado = avaliar_senha(senha_teste)

    print(f"\nClassificação: {resultado['classificacao']} ({resultado['pontuacao']})")
    print("Critérios:")
    print(f"- Pelo menos 12 caracteres: {'Sim' if resultado['tamanho_minimo_12'] else 'Não'}")
    print(f"- Letra minúscula: {'Sim' if resultado['minuscula'] else 'Não'}")
    print(f"- Letra maiúscula: {'Sim' if resultado['maiuscula'] else 'Não'}")
    print(f"- Número: {'Sim' if resultado['numero'] else 'Não'}")
    print(f"- Símbolo: {'Sim' if resultado['simbolo'] else 'Não'}")
