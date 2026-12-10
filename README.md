# Labpoint

Repositório do sistema de reserva de laboratorios e salas do Senai

**Alunos:** Nathan Candido Miguel, Luiza Moura, Ygor de Souza, Kevila Freitas, Vitor Rodrigues

**Turma:** ADS - 3º período

---

# Frontend

> [!WARNING]
> Versão recomendada do [NodeJs](https://nodejs.org/en/download) é 26 LTS ou superior

# Iniciando

```bash
npm install
npm run dev
```

Abra http://localhost:3000/ no seu navegador para ver o resultado.

---

# Backend

> [!WARNING]
> Versão recomendada do [.NET](https://dotnet.microsoft.com/pt-br/download) é 10 LTS ou superior

> [!WARNING]
> Para o banco de dados, recomendo baixar o [Docker](https://www.docker.com/) ou [Postgres](https://www.postgresql.org/)
>
> Caso esteja usando o postgre nativo, nao se esqueça de configurar as credencias de acesso em `./src/main/resources/application.json`

# Iniciando

```bash
dotnet restore
dotnet run
```

Abra http://localhost:8080/ no seu navegador para ver o resultado.

Abra http://localhost:8080/scalar no seu navegador para ver a documentação das rotas.

---

# Atualizar projeto

```bash
git submodule update --remote
```

## Ferramentas

<img src="top-gun.gif" width="300px" align="right">

- [Café](https://youtu.be/EoxVfN3iUFg?si=XSu6RRHCJZyEhZ5i&t=18)
- ["~~Determinação~~"](https://www.youtube.com/watch?v=kmcTEZTrsNg)
- ["~~Animo~~"](https://youtu.be/5L_Ek_CcREc?si=zl_g9FSA0HqjyhrC&t=45)
- [Suco pra relaxa](https://www.youtube.com/watch?v=32pHo_yc3Gg)
- [~~ChatGPT~~](https://chatgpt.com/)
- [~~Gemini~~](https://gemini.google.com/app?hl=pt-PT)
- [Dromedalho](https://www.youtube.com/shorts/JqKd0_KgFRk)
- [Crise de panico](https://youtu.be/xNE1Xo0pd-E?si=l6FtTAdwPFPhiNgL&t=26)

### AGPL-3.0

```
Copyright (c) the respective contributors, as shown by the AUTHORS file.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <http://www.gnu.org/licenses/>.
```