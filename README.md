create table conversation_history (
  id          uuid primary key default gen_random_uuid(),
  user_id     text,
  page_id     text,
  content     text,
  message_id  text unique,
  file_urls   text[],
  type        text,
  role        text,
  timestamp   bigint,
  is_process  boolean default false,
  upstash_id  text,
  created_at  timestamptz default now()
);
