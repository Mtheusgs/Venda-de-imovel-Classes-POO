# Real estate sales (OOP)

Terminal real estate catalog in Python, built to practice object-oriented programming.
Clients and brokers register, log in and work with the property catalog. Users are saved to a CSV file.

## Structure

| File | Role |
|---|---|
| `POO/main.py` | Menu: register, login, exit |
| `POO/usuario.py` | Base user class |
| `POO/cliente.py`, `POO/corretor.py` | Client and broker users |
| `POO/imovel.py` | Property |
| `POO/catalogo.py` | Property catalog |
| `POO/user_persistence.py` | Loads and saves users to `data.csv` |

## Run

```sh
cd POO
python main.py
```

See also [POO-IMOVEIS](https://github.com/Mtheusgs/POO-IMOVEIS), the group version of this project with its full commit history.
