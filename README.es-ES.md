<!-- markdownlint-disable MD033 -->

<h1 align="center">
    HALO: Orquestación Jerárquica Autónoma Orientada a la Lógica para Sistemas de LLM Multi-Agente
</h1>

<div align="center">
  <a href="https://arxiv.org/abs/2505.13516"><img src="https://img.shields.io/badge/Arxiv-2505.13516-b31b1b.svg?logo=arXiv" alt=""></a>
  <img src="https://img.shields.io/badge/License-MIT-red.svg" alt="License">
</div>

<p align="center">
  <br>
  <b>Autores: </b>
  <a href="https://www.semanticscholar.org/author/Zhipeng-Hou/2307312578">Zhipeng Hou</a>,
  <a href="https://github.com/Haaareally">Junyi Tang</a>,
  <a href="https://github.com/Xwwww-yp">Yipeng Wang</a>
  <br>
  <b>Contacto: </b>
  <a href="mailto:japhonehou@gmail.com">japhonehou@gmail.com</a>
</p>

<!-- markdownlint-enable MD033 -->

---

## 📌 Cita

Si encuentra nuestro trabajo útil para su investigación, por favor considere citar HALO de la siguiente manera:

```latex
@misc{hou2025halohierarchicalautonomouslogicoriented,
      title={HALO: Hierarchical Autonomous Logic-Oriented Orchestration for Multi-Agent LLM Systems}, 
      author={Zhipeng Hou and Junyi Tang and Yipeng Wang},
      year={2025},
      eprint={2505.13516},
      archivePrefix={arXiv},
      primaryClass={cs.MA},
      url={https://arxiv.org/abs/2505.13516}, 
}
```

## 📋️ Descripción General

![HALO funciona como un paradigma de tres etapas](./assets/overview.png)

<!-- markdownlint-disable MD033 -->

<details><summary>Resumen</summary>
    Los avances recientes en los Sistemas Multi-Agente (MAS) impulsados por Modelos de Lenguaje Extensos (LLMs) han demostrado un tremendo potencial en diversos escenarios de tareas. No obstante, los sistemas agenticos existentes suelen depender de espacios de diseño de roles de agente predefinidos y estructuras de comunicación estáticas, lo que limita su adaptabilidad y flexibilidad en entornos de interacción complejos y conduce a un rendimiento inferior en tareas altamente especializadas y de nivel experto. Para abordar estos problemas, presentamos HALO, un marco de colaboración multi-agente basado en una arquitectura de razonamiento jerárquico. Específicamente, incorporamos un agente de planificación de alto nivel para la descomposición de tareas, agentes de diseño de roles de nivel medio para la instanciación de agentes específicos de la subtarea, y agentes de inferencia de bajo nivel para la ejecución de la subtarea. Particularmente, la ejecución de la subtarea se reformula como un problema de búsqueda de flujo de trabajo estructurado, donde la Búsqueda de Árbol de Monte Carlo (MCTS) explora sistemáticamente el espacio de acción agentico para construir trayectorias de razonamiento óptimas. Además, dado que la mayoría de los usuarios carecen de experiencia en ingeniería de prompts, aprovechamos un módulo de Refinamiento Adaptativo de Prompts para transformar consultas brutas en prompts específicos de la tarea. Las evaluaciones empíricas en los conjuntos de datos de referencia de Generación de Código (HumanEval), Razonamiento General (MMLU) y Razonamiento Aritmético (MATH) destacan la efectividad de HALO, logrando una mejora promedio del 14.4% sobre las líneas base más avanzadas. Notablemente, HALO alcanza una ganancia de rendimiento de hasta el 13.3% en el tema de Escenarios Morales en el benchmark MMLU y hasta el 19.6% en el subárea de Álgebra en el benchmark MATH, indicando su competencia avanzada para abordar tareas altamente especializadas y de nivel experto.
</details>

<!-- markdownlint-enable MD033 -->

## ⚙️ Instalación

### 1. Crear virtualenv (recomendado)

```bash
conda create -n halo python=3.10
conda activate halo
```

### 2. Instalar paquetes

```bash
pip install -r requirements.txt
```

## 🔛 Inicio Rápido

### 1. Crear archivo de configuración de API

Cree el archivo `api_setting.json` en el directorio `HALO/configs` e inserte los siguientes contenidos (se recomienda GPT-4o):

```json
{
    "endpoints": "<base_url>/chat/completions",
    "api_key": "sk-xxx",
    "model": "xxx"
}
```

### 2. Modificar la consulta del usuario (opcional)

Localice el código entre la sección "user input begin" y la sección "user input ended" en el script `HALO/run.py`. Puede modificar el "QUERY" según lo que desee preguntar.

### 3. Ejecutar script (asegúrese de ejecutarlo en el directorio `HALO`)

```bash
python run.py
```

## 📝 Experimentos

Rendimiento de HALO a través de tres benchmarks. Las métricas incluyen $pass@1$ (%) para HumanEval, $accuracy$ (%) para MMLU y MATH, y $Avg.$ (%) para el rendimiento medio en tres ejecuciones. Todos los métodos se ejecutan con GPT-4o.

|             | Estructura                        | HumanEval | MMLU | MATH | Avg. |
|:-----------:|:--------------------------------:|:---------:|:----:|:----:|:----:|
| HALO (Ours) | Arquitectura jerárquica + MCTS    | 95.2      | 81.6 | 58.9 | 78.6 |

Estudio de ablación al eliminar el módulo de Refinamiento Adaptativo de Prompts y el agente de planificación de alto nivel en GPT-4o a través de tres benchmarks.

![Estudio de ablación de HALO](./assets/ablation_study.png)

### 1. HumanEval

#### 1.1 Para Windows, modifique el script del paquete `human-eval`, [consulte aquí](https://github.com/openai/human-eval/issues/45#issuecomment-2194144978)

#### 1.2 Ejecutar script (asegúrese de ejecutarlo en el directorio `HALO`)

```python
python ./experiment/human_eval/run.py
```

#### 1.3 Ver los resultados en el directorio `HALO/experiment/human_eval/results`

### 2. MMLU

#### 2.1 [**Descargar**](https://people.eecs.berkeley.edu/~hendrycks/data.tar) datasets de MMLU

#### 2.2 Descomprimir datasets y renombrar `MMLU_data`, moverlo al directorio `HALO/experiment/MMLU`

#### 2.3 Ejecutar script (asegúrese de ejecutarlo en el directorio `HALO`)

```python
python ./experiment/MMLU/run.py
```

#### 2.4 Ver los resultados en el directorio `HALO/experiment/MMLU/results`

### 3. MATH

#### 3.1 [**Descargar**](https://www.modelscope.cn/datasets/opencompass/competition_math/resolve/master/data/MATH.zip) datasets de MATH

#### 3.2 Descomprimir datasets y renombrar `MATH_data`, moverlo al directorio `HALO/experiment/MATH`

#### 3.3 Ejecutar script (asegúrese de ejecutarlo en el directorio `HALO`)

```python
python ./experiment/MATH/run.py
```

#### 3.4 Ver los resultados en el directorio `HALO/experiment/MATH/results`

### 4. Estudio de ablación

#### 4.1 Ejecutar script (asegúrese de ejecutarlo en el directorio `HALO`)

```python
python ./experiment/ablation_study/run_humaneval_w_o_prompt.py
python ./experiment/ablation_study/run_humaneval_w_o_task.py
python ./experiment/ablation_study/run_math_w_o_prompt.py
python ./experiment/ablation_study/run_math_w_o_task.py
python ./experiment/ablation_study/run_mmlu_w_o_prompt.py
python ./experiment/ablation_study/run_mmlu_w_o_task.py
```

#### 4.2 Ver los resultados en el directorio `HALO/experiment/ablation_study/results`

## 🎀 Agradecimientos

En nuestros experimentos, el preprocesamiento de datos se estandarizó en todas las tareas. Por lo tanto, nos referimos a [DyLAN](https://github.com/SALT-NLP/DyLAN), [HumanEval](https://github.com/openai/human-eval), [MMLU](https://github.com/hendrycks/test) y [MATH](https://github.com/hendrycks/math) en esta etapa.

## ⭐ Historial de Estrellas

[![Star History Chart](https://api.star-history.com/svg?repos=23japhone/HALO&type=Date)](https://star-history.com/#23japhone/HALO&Date)
