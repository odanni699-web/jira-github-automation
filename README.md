# jira-github-automation
Automatización de Jira mediante GitHub Actions
jobs:
  detectar-ticket:
    runs-on: ubuntu-latest

    steps:
      - name: Obtener codigo del repositorio
        uses: actions/checkout@v4

      - name: Detectar clave Jira
        shell: bash
        run: |
          BRANCH="${GITHUB_HEAD_REF:-${GITHUB_REF_NAME}}"
          COMMIT="${{ github.event.head_commit.message }}"

          echo "Rama actual: $BRANCH"
          echo "Mensaje del commit: $COMMIT"

          JIRA_KEY=$(echo "$BRANCH" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -n 1)

          if [ -z "$JIRA_KEY" ]; then
            JIRA_KEY=$(echo "$COMMIT" | grep -oE '[A-Z][A-Z0-9]+-[0-9]+' | head -n 1)
          fi

          if [ -n "$JIRA_KEY" ]; then
            echo "Clave Jira encontrada: $JIRA_KEY"
            echo "jira_key=$JIRA_KEY" >> "$GITHUB_OUTPUT"
          else
            echo "No se encontró ninguna clave Jira."
            echo "No se modificará ningún ticket."
          fi
