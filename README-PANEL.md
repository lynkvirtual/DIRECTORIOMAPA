# LYNK Panel interactivo
- Panel: https://www.lynk.directory/admin/ (login Supabase, solo admins)
- Ver: anuncios totales, clientes de pago, activos, por ciudad, domicilio, destacados.
- Intervenir: buscar, filtrar, editar datos, plan 350/450/500, permisos (destacado, domicilio, menú/comanda, reservas, verificado), apagar/encender anuncio, crear anuncio. Sin HTML ni subir código.
- Activación única (5 min, solo PADRINO por seguridad): 1) Supabase proyecto khwvkdzrigfenrwoxnht > SQL Editor, pegar supabase/migracion-panel.sql y Run. 2) Authentication > Users > Add user con su correo/contraseña. 3) SQL Editor: insert into public.admins(id) select id from auth.users where email='SU_CORREO' on conflict do nothing;
- Seguridad: RLS; anon solo lee activos; escritura solo admins; service_role nunca en navegador; contraseña nunca por chat.
