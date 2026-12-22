# Métodos e simulação

## Métodos — dados, score e linha de base

As respostas são persistidas sem converter omissão ou «não consigo avaliar» em zero. O score ponderado é normalizado para 0–100 sobre as respostas avaliáveis, e a cobertura é a fração do peso máximo efetivamente observado. O score comparativo requer cobertura de pelo menos 60% e três registos anteriores elegíveis e comparáveis; estes têm de pertencer à mesma versão de parâmetros e contexto, e as janelas de recordação de sete dias não se podem sobrepor.

A linha de base é a mediana dos três primeiros scores elegíveis do contexto. O limiar ativo é `max(5, 0,1 × S₀, 2 × MAD)`, usando MAD não escalada. A camada comparativa e a regra de declínio neurológico usam registos elegíveis comparáveis. O contexto considera a fase clínica vigente à data do registo, a cirurgia mais recente e um marco KPS apenas quando a variação entre avaliações consecutivas é de pelo menos 20 pontos ou cruza 70. A expiração KPS aos 180 dias não cria, por si só, um novo contexto. Estas escolhas são parâmetros demonstrativos, não validados clinicamente.

O corte de duas respostas cognitivas não avaliáveis evita tratar uma única resposta desconhecida como evidência de insuficiência cognitiva global, sem a converter em ausência de sintoma; é uma regra operacional, ainda sem validação clínica. A janela KPS de 180 dias é uma política conservadora de atualidade para não aplicar indefinidamente uma avaliação funcional antiga; não representa uma validade clínica estabelecida e requer confirmação da equipa.

## Resultados — coorte sintética reproduzível

Executar `npx ts-node src/simulacoes/estudo-limiar.ts` imprime a tabela JSON. A simulação usa 500 trajetórias estáveis e 500 com progressão sintética, 52 observações semanais e sementes fixas. A coorte estável recebe ruído normal independente com desvio-padrão sorteado entre 2 e 5 pontos; a coorte progressiva começa a aumentar linearmente depois da semana 12. Mede-se a proporção de doentes estáveis com pelo menos um falso alarme ao longo do ano, o número de doentes com progressão que já tinham dado um falso alarme antes da semana 12, a taxa de deteção e a mediana de dias até à deteção. Como o doente continua a ser acompanhado depois de um alarme, a deteção é o primeiro alarme a partir da semana 12, mesmo que tenha havido falsos alarmes antes.

Comparam-se a regra atual; MAD multiplicada por 1,4826; variação relativa de 10% do intervalo restante até 100; persistência de dois registos; e linhas de base com k=4 e k=5. O corte relativo de 10% é uma hipótese de simulação, não uma recomendação clínica. O script e a semente permitem repetir os valores; o resultado é apenas sensibilidade a pressupostos sintéticos e não estima desempenho clínico real.

| Variante | Estáveis com falso alarme | Progressivos com falso alarme antes da semana 12 | Detetados | Mediana até deteção |
|---|---:|---:|---:|---:|
| Atual: `max(5; 0,1×S₀; 2×MAD)` | 70,4% | 190 | 100% | 17,5 dias |
| MAD escalada: `2×1,4826×MAD` | 62,4% | 162 | 100% | 21 dias |
| Variação relativa de 10% | 71,8% | 186 | 100% | 21 dias |
| Persistência: 2 registos | 29,0% | 42 | 100% | 28 dias |
| Linha de base k=4 | 76,4% | 186 | 100% | 17,5 dias |
| Linha de base k=5 | 72,6% | 163 | 100% | 21 dias |

Todas as variantes acabam por detetar todos os doentes com progressão; o que as distingue é a proporção de doentes estáveis com falsos alarmes e o atraso até à deteção. A persistência de dois registos reduz muito os falsos alarmes (29,0% contra 70,4%), à custa de uma deteção mais tardia (mediana de 28 contra 17,5 dias).

> Correção (dezembro de 2026): a versão anterior desta tabela tinha dois erros de contagem no script. A «taxa de deteção» só considerava o primeiro alarme de cada doente, pelo que os doentes com um falso alarme antes da semana 12 contavam como não detetados (por exemplo, 62,0% em vez de 100% na regra atual). A coluna «falsos alarmes por doente-mês» era, na verdade, o número de doentes estáveis com pelo menos um alarme dividido pelos doente-meses (0,0589 corresponde a 70,4% dos doentes estáveis). As regras do motor de alertas não mudaram.

Com uma submissão semanal e linha de base de k registos, há `7 × k` dias desde o primeiro registo até à disponibilidade da camada comparativa (21 dias para k=3; 28 para k=4; 35 para k=5). A falta de cobertura ou intervalos maiores prolongam este período.
