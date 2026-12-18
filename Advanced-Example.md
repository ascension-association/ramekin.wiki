A full-stack [TodoMVC](https://todomvc.com) app, with a web page, an API and a SQLite database, as one small Go server. It shows a two-stage definition file that compiles for the device without emulation, a persistent database in `/data`, and a health check that exercises the app. Its releases are published in [ramekin-advanced-example](https://github.com/ascension-association/ramekin-advanced-example/releases).

Start with step 1 of the Web Page Example, using `ramekin init todomvc` instead of `ramekin init hello-web`. Then:

**1. Write the app.** Create `main.go`, the whole server:

```go
// todomvc serves a TodoMVC app: the page, a JSON API, and SQLite storage.
package main

import (
	"database/sql"
	_ "embed"
	"encoding/json"
	"flag"
	"log"
	"net/http"

	_ "modernc.org/sqlite"
)

//go:embed index.html
var page []byte

type todo struct {
	ID        int64  `json:"id"`
	Title     string `json:"title"`
	Completed bool   `json:"completed"`
}

func main() {
	addr := flag.String("addr", ":80", "listen address")
	dbPath := flag.String("db", "/data/todos.db", "SQLite database; keep it in /data so it survives updates")
	flag.Parse()

	db, err := sql.Open("sqlite", *dbPath)
	if err != nil {
		log.Fatal(err)
	}
	db.SetMaxOpenConns(1)
	if _, err := db.Exec(`CREATE TABLE IF NOT EXISTS todos (
		id INTEGER PRIMARY KEY, title TEXT NOT NULL, completed INTEGER NOT NULL DEFAULT 0)`); err != nil {
		log.Fatal(err)
	}

	http.HandleFunc("GET /{$}", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "text/html; charset=utf-8")
		w.Write(page)
	})
	http.HandleFunc("GET /api/todos", func(w http.ResponseWriter, r *http.Request) {
		rows, err := db.Query(`SELECT id, title, completed FROM todos ORDER BY id`)
		if err != nil {
			http.Error(w, err.Error(), http.StatusInternalServerError)
			return
		}
		defer rows.Close()
		todos := []todo{}
		for rows.Next() {
			var t todo
			if err := rows.Scan(&t.ID, &t.Title, &t.Completed); err != nil {
				http.Error(w, err.Error(), http.StatusInternalServerError)
				return
			}
			todos = append(todos, t)
		}
		json.NewEncoder(w).Encode(todos)
	})
	http.HandleFunc("POST /api/todos", func(w http.ResponseWriter, r *http.Request) {
		var t todo
		if err := json.NewDecoder(r.Body).Decode(&t); err != nil || t.Title == "" {
			http.Error(w, "a title is required", http.StatusBadRequest)
			return
		}
		res, err := db.Exec(`INSERT INTO todos (title) VALUES (?)`, t.Title)
		if err != nil {
			http.Error(w, err.Error(), http.StatusInternalServerError)
			return
		}
		t.ID, _ = res.LastInsertId()
		json.NewEncoder(w).Encode(t)
	})
	http.HandleFunc("PATCH /api/todos/{id}", func(w http.ResponseWriter, r *http.Request) {
		var t todo
		if err := json.NewDecoder(r.Body).Decode(&t); err != nil {
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		exec(w, `UPDATE todos SET completed = ? WHERE id = ?`, db, t.Completed, r.PathValue("id"))
	})
	http.HandleFunc("DELETE /api/todos/{id}", func(w http.ResponseWriter, r *http.Request) {
		exec(w, `DELETE FROM todos WHERE id = ?`, db, r.PathValue("id"))
	})
	http.HandleFunc("DELETE /api/todos", func(w http.ResponseWriter, r *http.Request) {
		exec(w, `DELETE FROM todos WHERE completed`, db) // "Clear completed"
	})

	log.Printf("todomvc on %s, data in %s", *addr, *dbPath)
	log.Fatal(http.ListenAndServe(*addr, nil))
}

func exec(w http.ResponseWriter, query string, db *sql.DB, args ...any) {
	if _, err := db.Exec(query, args...); err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	w.WriteHeader(http.StatusNoContent)
}
```

Create `index.html`, the page the server embeds:

```html
<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>todos</title>
<style>
  body { font: 16px system-ui, sans-serif; background: #f5f5f5; max-width: 32rem; margin: 2rem auto; padding: 0 1rem; }
  h1 { text-align: center; font-weight: 200; font-size: 4rem; color: #b83f45; margin: 0 0 1rem; }
  .app { background: #fff; box-shadow: 0 2px 6px rgb(0 0 0 / .15); }
  #new { width: 100%; box-sizing: border-box; padding: 1rem; font-size: 1.25rem; border: 0; border-bottom: 1px solid #eee; }
  ul { list-style: none; margin: 0; padding: 0; }
  li { display: flex; align-items: center; gap: .75rem; padding: .75rem 1rem; border-bottom: 1px solid #eee; }
  li span { flex: 1; }
  li.done span { text-decoration: line-through; color: #999; }
  button { border: 0; background: none; cursor: pointer; color: #777; }
  li button { color: #b83f45; font-size: 1.25rem; }
  footer { display: flex; justify-content: space-between; padding: .75rem 1rem; color: #777; font-size: .875rem; }
</style>
<h1>todos</h1>
<div class="app">
  <input id="new" placeholder="What needs to be done?" autofocus>
  <ul id="list"></ul>
  <footer><span id="left"></span><button id="clear">Clear completed</button></footer>
</div>
<script>
const $ = id => document.getElementById(id);
const api = (path, method = "GET", body) =>
  fetch("/api/todos" + path, { method, body: body && JSON.stringify(body) })
    .then(r => (r.status === 200 ? r.json() : null));

async function render() {
  const todos = await api("");
  $("list").replaceChildren(...todos.map(t => {
    const li = document.createElement("li");
    li.className = t.completed ? "done" : "";
    li.innerHTML = '<input type="checkbox"><span></span><button title="Delete">×</button>';
    li.querySelector("span").textContent = t.title;
    const box = li.querySelector("input");
    box.checked = t.completed;
    box.onchange = () => api("/" + t.id, "PATCH", { completed: box.checked }).then(render);
    li.querySelector("button").onclick = () => api("/" + t.id, "DELETE").then(render);
    return li;
  }));
  const left = todos.filter(t => !t.completed).length;
  $("left").textContent = left + (left === 1 ? " item left" : " items left");
}

$("new").onkeydown = e => {
  const title = e.target.value.trim();
  if (e.key !== "Enter" || !title) return;
  e.target.value = "";
  api("", "POST", { title }).then(render);
};
$("clear").onclick = () => api("", "DELETE").then(render);
render();
</script>
```

Fetch the SQLite driver, which is pure Go, so cross-compiling needs no C toolchain:

```sh
go mod init todomvc && go mod tidy
```

Replace the generated `example.def` with this two-stage [definition file](https://apptainer.org/docs/user/main/definition_files.html). The first stage compiles the server, and the second is what runs on the device:

```singularity
# Build stage: runs on the workstation's architecture and cross-compiles for
# the device ({{ TARGETOS }}/{{ TARGETARCH }}), so no emulation is needed.
Bootstrap: docker
From: cgr.dev/chainguard/go:latest
Stage: build

%files
    go.mod /src/
    go.sum /src/
    main.go /src/
    index.html /src/

%post
    cd /src
    # /cache persists between builds, so rebuilds take seconds.
    export GOMODCACHE=/cache/go/mod GOCACHE=/cache/go/build
    CGO_ENABLED=0 GOOS={{ TARGETOS }} GOARCH={{ TARGETARCH }} go build -trimpath -ldflags=-s -o /todomvc .

# Final stage: what runs on the device, built for its platform. todomvc is a
# static binary that runs no other programs, so Chainguard's static image is
# enough: CA certificates, time zone data, and no shell or libc to patch.
Bootstrap: docker
From: cgr.dev/chainguard/static:latest
Stage: final

%files from build
    /todomvc /usr/bin/todomvc

%runscript
    # The database lives in /data, which persists across updates and rollbacks.
    exec /usr/bin/todomvc -addr :80 -db /data/todos.db "$@"
```

**2. Build.** The first build takes about 30 seconds, including the vulnerability scan; rebuilds take about 10. It produces a 4 MiB SIF. The static image has no shell or libc, so expect zero findings.

```sh
ramekin build
```

**3. Create and flash a development device.**

```sh
ramekin device init todo --no-updates --health-http http://127.0.0.1/api/todos
gok -i todo overwrite --full /dev/sdX      # use your SD card or disk; this erases it
```

- `--no-updates` makes this a dev device: it accepts `ramekin push` and ignores release channels.
- `--health-http` makes the device accept a new release only after the API answers, which also proves the database opened.

**4. Push it and add some todos.**

```sh
ramekin push todo                          # OK: todo is running dev-…
```

Open `http://todo/` in a browser and add a few todos. Or use the API:

```sh
curl -X POST -d '{"title":"Buy milk"}' http://todo/api/todos
curl http://todo/api/todos                 # [{"id":1,"title":"Buy milk","completed":false}]
```

**5. Change the title and push again.**

```sh
sed -i 's|>todos<|>Ramekin todos<|g' index.html
ramekin build && ramekin push todo --version todo-2
curl http://todo/api/todos                 # your todos survived the update
ramekin status todo                        # current: todo-2, previous: the first push
ramekin logs todo -f
```

Reload the page to see the new title. The database lives in `/data`, which persists across updates and rollbacks. If a new version fails its health check, the device keeps running the old one, and `push` reports `ROLLED BACK`.
