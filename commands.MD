
echo ".env" >> .gitignore

set -a
. ./.env
set +a


supabase db dump \
  --db-url "${SRC_DB_URL}" \
  -f roles.sql \
  --role-only

supabase db dump \
  --db-url "${SRC_DB_URL}" \
  -f schema.sql


pg_dump \
  --data-only \
  --no-owner \
  --table=public.industries \
  --table=public.forces \
  --table=public.functions \
  --table=public.segments \
  --table=public.categories \
  --table=public.trends \
  --table=public.attributes \
  "${SRC_DB_URL}" \
  > data_subset_copy.sql


pg_dump \
  --data-only \
  --no-owner \
  --table=public.industries \
  --table=public.forces \
  --table=public.functions \
  --table=public.segments \
  --table=public.categories \
  --table=public.trends \
  --table=public.attributes \
  "${SRC_DB_URL}" \
  > data_subset_copy.sql


psql \
  --single-transaction \
  --set ON_ERROR_STOP=1 \
  --file roles.sql \
  --file schema.sql \
  --dbname "${DST_DB_URL}"

psql \
  --single-transaction \
  --set ON_ERROR_STOP=1 \
  --file data_subset_copy.sql \
  --dbname "${DST_DB_URL}"