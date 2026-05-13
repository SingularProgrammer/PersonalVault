# Personal Vault

Open-source, Supabase-based cloud storage and collection manager accessible via the web.

## Features

* Collection Management: Create and organize items within specific collections.
* Supported Item Types: Save text notes, URL links, and image uploads.
* Tagging System: Create custom colored tags, assign them to items, and filter your collections.
* View Modes: Toggle between grid and list views.
* Bulk Operations: Select multiple items for batch deletion or bulk tagging.
* Drag and Drop: Upload images easily by dragging and dropping files into the interface.
* Pagination: Manage large collections efficiently with built-in pagination limits.
* Authentication: Integrated user registration and login system via Supabase.

# Setup Instructions

1. Create a free project on Supabase.
2. Open the SQL Editor in the Supabase dashboard and execute the SQL code provided below. This will automatically create the necessary tables, storage buckets, and security policies.
3. Open the downloaded index.html file in any text editor.
4. Locate the Supabase configuration section near the bottom of the file:
```
    const SUPABASE_URL = 'https://<Your Project Id>.supabase.co'; 
    const SUPABASE_ANON_KEY = 'YOUR_ANON_KEY';
```

5. Replace the placeholder values with your actual Supabase Project URL and anon key (These can be found in your Supabase dashboard under Project Settings -> API).
6. Open index.html in a web browser to use it locally, or deploy it to a web hosting service.

## SQL Code
```SQL
CREATE TABLE public."Collections" (
    id uuid NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
    created_at timestamp with time zone NOT NULL DEFAULT now(),
    user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    name text NOT NULL
);

CREATE TABLE public."Items" (
    id uuid NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
    created_at timestamp with time zone NOT NULL DEFAULT now(),
    collection_id uuid NOT NULL REFERENCES public."Collections"(id) ON DELETE CASCADE,
    type text NOT NULL,
    title text,
    content text NOT NULL
);

CREATE TABLE IF NOT EXISTS public."Tags" (
    id uuid NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
    created_at timestamp with time zone NOT NULL DEFAULT timezone('utc'::text, now()),
    user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    name text NOT NULL,
    color text NOT NULL DEFAULT '#6366f1'
);

CREATE TABLE IF NOT EXISTS public."ItemTags" (
    id uuid NOT NULL DEFAULT gen_random_uuid() PRIMARY KEY,
    item_id uuid NOT NULL REFERENCES public."Items"(id) ON DELETE CASCADE,
    tag_id uuid NOT NULL REFERENCES public."Tags"(id) ON DELETE CASCADE,
    UNIQUE(item_id, tag_id)
);

ALTER TABLE public."Collections" ENABLE ROW LEVEL SECURITY;
ALTER TABLE public."Items" ENABLE ROW LEVEL SECURITY;
ALTER TABLE public."Tags" ENABLE ROW LEVEL SECURITY;
ALTER TABLE public."ItemTags" ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view their own collections"
    ON public."Collections" FOR SELECT
    USING (auth.uid() = user_id);

CREATE POLICY "Users can insert collections"
    ON public."Collections" FOR INSERT
    WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update their own collections"
    ON public."Collections" FOR UPDATE
    USING (auth.uid() = user_id)
    WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own collections"
    ON public."Collections" FOR DELETE
    USING (auth.uid() = user_id);

CREATE POLICY "Users can view their own items"
    ON public."Items" FOR SELECT
    USING (collection_id IN (SELECT id FROM public."Collections" WHERE user_id = auth.uid()));

CREATE POLICY "Users can add items to their own collections"
    ON public."Items" FOR INSERT
    WITH CHECK (collection_id IN (SELECT id FROM public."Collections" WHERE user_id = auth.uid()));

CREATE POLICY "Users can update their own items"
    ON public."Items" FOR UPDATE
    USING (collection_id IN (SELECT id FROM public."Collections" WHERE user_id = auth.uid()))
    WITH CHECK (collection_id IN (SELECT id FROM public."Collections" WHERE user_id = auth.uid()));

CREATE POLICY "Users can delete their own items"
    ON public."Items" FOR DELETE
    USING (collection_id IN (SELECT id FROM public."Collections" WHERE user_id = auth.uid()));

CREATE POLICY "Users can manage their own tags" 
    ON public."Tags" FOR ALL 
    USING (auth.uid() = user_id);

CREATE POLICY "Users can manage tags on their items" 
    ON public."ItemTags" FOR ALL 
    USING (
        EXISTS (
            SELECT 1 FROM public."Items" i
            JOIN public."Collections" c ON i.collection_id = c.id
            WHERE i.id = public."ItemTags".item_id AND c.user_id = auth.uid()
        )
    );

INSERT INTO storage.buckets (id, name, public) 
VALUES ('uploads', 'uploads', true)
ON CONFLICT (id) DO NOTHING;

CREATE POLICY "Anyone can view images (Public Access)"
    ON storage.objects FOR SELECT
    USING (bucket_id = 'uploads');

CREATE POLICY "Authenticated users can upload images"
    ON storage.objects FOR INSERT
    WITH CHECK (bucket_id = 'uploads' AND auth.role() = 'authenticated');

CREATE POLICY "Users can delete their own images"
    ON storage.objects FOR DELETE
    USING (bucket_id = 'uploads' AND auth.uid() = owner);
```