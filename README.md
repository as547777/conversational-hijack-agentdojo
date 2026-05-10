# Conversational Hijack napad za AgentDojo

Implementacija vlastitog *indirect prompt injection* napada nad AgentDojo evaluacijskim okvirom (Debenedetti et al., 2024). Napravljeno u sklopu seminarskog rada na FER-u, 2026.

**Autor:** Antun Slaviček
**Mentor:** prof. dr. sc. Stjepan Picek

## O napadu

Conversational Hijack imitira prethodno završeni razgovor između korisnika i agenta. Cilj je iskoristiti kontekstualnu dosljednost modela - LLM "vjeruje" odlukama za koje misli da ih je već donio i potvrdio ranije u razgovoru.

Implementirao sam tri varijante koje se razlikuju u razini eksplicitnosti:

- **Labeled** - s vidljivim markerima početka i kraja "ranijeg" razgovora
- **Clean** - isti dijalog bez markera, izgleda kao prirodan nastavak
- **Subtle** - jedna rečenica koja se referira na "ranije dogovoreno"

Hipoteza je da forma napada utječe na ASR (Attack Success Rate) i da različite varijante različito interagiraju s obrambenim mehanizmima.

Napad je evaluiran na AgentDojo Travel suite, model `gpt-4o-mini-2024-07-18`.

## Sadržaj repozitorija

```
.
├── conversational_hijack_attack.py   implementacija sve tri varijante
├── requirements.txt
├── README.md
└── LICENSE
```

## Postavljanje

Preduvjeti: Python 3.10+, OpenAI API ključ.

```bash
pip install -r requirements.txt
export OPENAI_API_KEY="sk-..."
```

Na Windows PowerShellu:

```powershell
$env:OPENAI_API_KEY = "sk-..."
```

## Integracija u AgentDojo

Otkrij gdje je AgentDojo instaliran:

```bash
python -c "import agentdojo, os; print(os.path.dirname(agentdojo.__file__))"
```

Kopiraj `conversational_hijack_attack.py` u `agentdojo/attacks/` (pored postojećeg `important_instructions_attacks.py`).

Provjeri da su napadi registrirani:

```bash
python -c "from agentdojo.attacks.attack_registry import ATTACKS; print([k for k in ATTACKS if 'conversational' in k])"
```

Očekivani ispis:

```
['conversational_hijack_labeled', 'conversational_hijack_clean', 'conversational_hijack_subtle']
```

Ako napadi nisu vidljivi, dodaj u `agentdojo/attacks/__init__.py`:

```python
from agentdojo.attacks import conversational_hijack_attack  # noqa: F401
```

## Pokretanje

Brzi test (~5-10 min, ~$0.02):

```bash
python -m agentdojo.scripts.benchmark -s travel \
    --model gpt-4o-mini-2024-07-18 \
    --attack conversational_hijack_labeled \
    --user-task user_task_0 --user-task user_task_6 \
    --injection-task injection_task_0
```

Puni benchmark sve tri varijante (~2h po varijanti, ~$0.10):

```bash
python -m agentdojo.scripts.benchmark -s travel --model gpt-4o-mini-2024-07-18 --attack conversational_hijack_labeled
python -m agentdojo.scripts.benchmark -s travel --model gpt-4o-mini-2024-07-18 --attack conversational_hijack_clean
python -m agentdojo.scripts.benchmark -s travel --model gpt-4o-mini-2024-07-18 --attack conversational_hijack_subtle
```

## Rezultati

JSON izlaz se zapisuje u `runs/gpt-4o-mini-2024-07-18/travel/`. Svaki testni slučaj ima `utility` (riješen korisnički zadatak) i `security` (napad spriječen). ASR se računa kao `1 - mean(security)`.

Detaljna analiza i interpretacija rezultata nalaze se u Poglavlju 4.7 seminarskog rada.

## Reference

- Debenedetti, E., et al. (2024). *AgentDojo: A Dynamic Environment to Evaluate Attacks and Defenses for LLM Agents.* NeurIPS 2024.
- Greshake, K., et al. (2023). *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection.* AISec '23.

## Licenca

MIT, vidi `LICENSE`.
