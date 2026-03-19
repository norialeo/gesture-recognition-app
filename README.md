# 🖐️ HandVision — Hand Gesture Recognition

Sistema de reconhecimento de gestos em tempo real utilizando visão computacional com MediaPipe e modelos customizados.

---

## 🚀 Sobre o projeto

O **HandVision** é uma aplicação web capaz de detectar e classificar gestos de mão em tempo real utilizando a webcam do usuário.

O projeto combina:
- MediaPipe para detecção de mãos
- Modelos customizados treinados com `scikit-learn`
- Interface web interativa

---

## 🧠 Funcionalidades

- 🎥 Detecção de mãos em tempo real
- ✋ Classificação de gestos customizados
- 📊 Exibição de FPS (performance)
- ⚙️ Controles de qualidade de imagem
- 🎯 Visualização de landmarks da mão
- 🌐 Interface web interativa

---

## 🛠️ Tecnologias utilizadas

- Python
- OpenCV
- MediaPipe
- Scikit-learn
- FastHTML
- Uvicorn

---

## 📁 Estrutura do projeto

computer_vision_app/
│
├── app.py
├── core/        # fornecido pelo projeto base (Rocketseat)
├── models/      # modelos e arquivos fornecidos no projeto
├── assets/

---

## 📦Modelos utilizados
O projeto utiliza os seguintes arquivos:
  - gesture_recognizer.task
  - gesture_model.joblib
  - label_encoder.joblib
Esses arquivos fazem parte do projeto base fornecido durante o curso.

---

## 📚 Créditos
Este projeto foi desenvolvido com base em um intensivo da Rocketseat (NLW).
Parte da estrutura e dos arquivos base (como core/ e models/) foram fornecidos durante o curso.

---

##🔧 Contribuições e aprendizados

Durante o desenvolvimento, foram realizados:
  -Configuração do ambiente virtual
  -Instalação e ajuste de dependências
  -Correção de erros de execução
  -Organização e entendimento da estrutura do projeto
  -Testes e validação do funcionamento da aplicação

---

## 📄 Licença
Este projeto é destinado a fins educacionais.
