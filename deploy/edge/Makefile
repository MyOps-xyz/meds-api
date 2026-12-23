# Frontal mutualisé — opérations courantes.
# Toutes les cibles s'exécutent depuis deploy/edge/.

# Fichiers compose à utiliser. Un serveur peut en ajouter dans la variable
# COMPOSE_FILE du .env (réseau ou certificats d'un autre service). Un `-f`
# explicite ignorerait cette variable, et Caddy serait recréé sans eux : les
# cibles ci-dessous complètent donc la liste au lieu de la remplacer.
COMPOSE_FILES := $(or $(COMPOSE_FILE),$(shell sed -n 's/^COMPOSE_FILE=//p' .env 2>/dev/null | tail -n 1),docker-compose.yml)

COMPOSE := COMPOSE_FILE="$(COMPOSE_FILES)" docker compose
COMPOSE_CLOUDFLARE := COMPOSE_FILE="$(COMPOSE_FILES):compose.cloudflare.yml" docker compose

# Validation dans un conteneur jetable et sans réseau : avec le même réseau que
# le frontal en service, une IP fixe serait refusée (« Address already in use »).
VALIDATE := run --rm --no-deps --entrypoint caddy caddy \
	validate --config /etc/caddy/Caddyfile --adapter caddyfile

.DEFAULT_GOAL := help

.PHONY: help
help: ## Afficher cette aide
	@grep -hE '^[a-zA-Z_-]+:.*?## ' $(MAKEFILE_LIST) \
		| awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-12s\033[0m %s\n", $$1, $$2}'

.PHONY: network
network: ## Créer le réseau Docker partagé `edge` (idempotent)
	@docker network inspect edge >/dev/null 2>&1 \
		|| docker network create edge

.PHONY: up
up: network validate ## Démarrer le frontal (ACME)
	$(COMPOSE) up -d

.PHONY: up-cloudflare
up-cloudflare: network validate-cloudflare ## Démarrer le frontal derrière Cloudflare
	@test -f certs/origin.pem || { echo "certs/origin.pem absent — voir README.md §Cloudflare" ; exit 1 ; }
	@test -f certs/cloudflare-origin-pull-ca.pem || \
		{ echo "certs/cloudflare-origin-pull-ca.pem absent — Authenticated Origin Pulls non configuré" ; exit 1 ; }
	$(COMPOSE_CLOUDFLARE) up -d

.PHONY: validate-cloudflare
validate-cloudflare: ## Valider la configuration Cloudflare sans redémarrer
	COMPOSE_FILE="$(COMPOSE_FILES):compose.cloudflare.yml:compose.validate.yml" docker compose $(VALIDATE)

.PHONY: down
down: ## Arrêter le frontal (les volumes de certificats sont conservés)
	$(COMPOSE) down

.PHONY: validate
validate: ## Valider la configuration sans redémarrer
	COMPOSE_FILE="$(COMPOSE_FILES):compose.validate.yml" docker compose $(VALIDATE)

.PHONY: reload
reload: validate ## Recharger à chaud après ajout ou modification d'un service
	$(COMPOSE) exec caddy caddy reload --config /etc/caddy/Caddyfile

.PHONY: restart
restart: validate ## Redémarrer après modification du Caddyfile lui-même (quelques secondes de coupure)
	$(COMPOSE) restart caddy

.PHONY: fmt
fmt: ## Reformater les fichiers Caddyfile (`caddy fmt` n'accepte qu'un fichier à la fois)
	@for f in Caddyfile Caddyfile.cloudflare conf.d/*.caddy; do \
		docker run --rm -v $(PWD):/w -w /w caddy:2.11.4-alpine \
			caddy fmt --overwrite "$$f" && echo "  formaté : $$f"; \
	done

.PHONY: logs
logs: ## Suivre le journal du frontal
	$(COMPOSE) logs -f caddy

.PHONY: routes
routes: ## Lister les domaines effectivement servis
	@grep -hE '^[a-z0-9{$$].*\{$$' conf.d/*.caddy | sed 's/ *{$$//'

.PHONY: ca
ca: ## Exporter l'AC interne de Caddy (environnements en .localhost)
	$(COMPOSE) exec caddy \
		cat /data/caddy/pki/authorities/local/root.crt > caddy-root.crt
	@echo "Écrit dans caddy-root.crt — l'importer dans le trousseau du poste :"
	@echo "  sudo security add-trusted-cert -d -r trustRoot \\"
	@echo "    -k /Library/Keychains/System.keychain caddy-root.crt"

.PHONY: backup
backup: ## Sauvegarder les certificats et la clé de compte ACME
	docker run --rm -v edge_caddy-data:/d:ro -v $(PWD):/out alpine \
		tar czf /out/caddy-data-backup.tar.gz -C /d .
	@echo "Écrit dans caddy-data-backup.tar.gz"
