bssc@bssc-VirtualBox:~$ # 1. Ver o schema atual do SQLite
sqlite3 ~/.config/BSSC/bssc.db ".schema"
CREATE TABLE system_config (
        id INTEGER PRIMARY KEY CHECK(id = 1),
        
        -- Horário Padrão
        horario_padrao_inicio TIME NOT NULL DEFAULT '08:00:00',
        horario_padrao_fim TIME NOT NULL DEFAULT '19:00:00',
        horas_trabalho_padrao REAL NOT NULL DEFAULT 9,
        tolerancia_entrada_padrao INTEGER NOT NULL DEFAULT 10,
        dias_trabalho_padrao TEXT NOT NULL DEFAULT '1,2,3,4,5',
        
        -- Tolerâncias de Inferência
        tolerancia_antes_inicio INTEGER NOT NULL DEFAULT 15,
        tolerancia_apos_fim INTEGER NOT NULL DEFAULT 30,
        lacuna_maxima_inferencia INTEGER NOT NULL DEFAULT 180,
        horas_apos_fim_fechar INTEGER NOT NULL DEFAULT 2,
        
        -- 🆕 NOVA LÓGICA DE PICAGENS
        processar_ultima_saida INTEGER DEFAULT 1 CHECK(processar_ultima_saida IN (0,1)),
        tolerancia_picagens_multiplas INTEGER DEFAULT 300,
        alerta_multiplas_picagens INTEGER DEFAULT 4,
        
        -- Timezone
        timezone TEXT NOT NULL DEFAULT 'Africa/Luanda',
        
        -- Cálculos
        percentual_super_atraso REAL NOT NULL DEFAULT 0.5,
        
        -- Empresa
        nome_empresa TEXT DEFAULT 'BSSC',
        sigla_empresa TEXT DEFAULT 'BSSC',
        
        -- Metadados
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
      );
CREATE TABLE users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,

      nome TEXT NOT NULL,
      email TEXT UNIQUE,
      senha TEXT,

      -- Dados biométricos NÃO únicos globalmente
      biometric_template TEXT,
      biometric_id INTEGER,

      role TEXT CHECK(role IN ('employee', 'admin', 'super_admin'))
           NOT NULL DEFAULT 'employee',

      telefone TEXT,
      endereco TEXT,

      estado_conta TEXT CHECK(
        estado_conta IN ('ativa', 'inativa', 'ferias', 'ausente', 'licenca')
      ) DEFAULT 'ativa',

      last_login DATETIME,
      created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
      updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
    );
CREATE TABLE sqlite_sequence(name,seq);
CREATE TABLE tokens (
        email TEXT PRIMARY KEY,
        refresh_hash TEXT,
        access TEXT,
        updated_at TEXT
      );
CREATE TABLE users_rh (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL UNIQUE,
        cargo TEXT,
        departamento TEXT,
        chaveRH TEXT,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE CASCADE
      );
CREATE TABLE work_schedules (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        hora_entrada TIME NOT NULL,
        tolerancia_entrada INTEGER DEFAULT 10,
        hora_saida TIME NOT NULL,
        horas_trabalho REAL,
        turno TEXT CHECK(turno IN ('manha', 'tarde', 'noite', 'integral')) NOT NULL,
        dias_semana TEXT,
        data_inicio DATE,
        data_fim DATE,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
      );
CREATE TABLE escalas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nome TEXT NOT NULL,
        horario_inicio TIME NOT NULL,
        horario_fim TIME NOT NULL,
        dias_semana TEXT NOT NULL,
        descricao TEXT,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
      , is_turno_noturno INTEGER DEFAULT 0 CHECK(is_turno_noturno IN (0,1)));
CREATE TABLE user_escalas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        escala_id INTEGER NOT NULL,
        data_inicio DATE NOT NULL,
        data_fim DATE,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        
        adicionado_por INTEGER,
        modificado_por INTEGER,
        
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (escala_id) REFERENCES escalas(id) ON DELETE CASCADE,
        FOREIGN KEY (adicionado_por) REFERENCES users(id) ON DELETE SET NULL,
        FOREIGN KEY (modificado_por) REFERENCES users(id) ON DELETE SET NULL,
        
        UNIQUE(user_id, escala_id)
      );
CREATE TABLE horas_extras (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nome TEXT NOT NULL,
        motivo TEXT CHECK(motivo IN (
          'trabalho_extra',
          'projeto_urgente',
          'manutencao',
          'evento_especial',
          'outro'
        )) NOT NULL,
        descricao TEXT,
        data DATE NOT NULL,
        hora_inicio TIME NOT NULL,
        hora_fim TIME NOT NULL,
        criado_por INTEGER NOT NULL,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (criado_por) REFERENCES users(id) ON DELETE SET NULL
      );
CREATE TABLE horas_extras_usuarios (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        hora_extra_id INTEGER NOT NULL,
        usuario_id INTEGER NOT NULL,
        status TEXT CHECK(status IN (
          'pendente',
          'confirmado',
          'recusado',
          'concluido'
        )) DEFAULT 'pendente',
        observacoes TEXT,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (hora_extra_id) REFERENCES horas_extras(id) ON DELETE CASCADE,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        UNIQUE(hora_extra_id, usuario_id)
      );
CREATE TABLE departamentos (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        nome TEXT NOT NULL UNIQUE,
        sigla TEXT NOT NULL UNIQUE,
        responsavel_id INTEGER,
        descricao TEXT,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (responsavel_id) REFERENCES users(id) ON DELETE SET NULL
      );
CREATE TABLE departamentos_usuarios (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        departamento_id INTEGER NOT NULL,
        usuario_id INTEGER NOT NULL,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (departamento_id) REFERENCES departamentos(id) ON DELETE CASCADE,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        UNIQUE(departamento_id, usuario_id)
      );
CREATE TABLE devices (
      id TEXT PRIMARY KEY,
      nome TEXT NOT NULL,
      marca TEXT NOT NULL,
      modelo TEXT NOT NULL,
      endereco_ip TEXT NOT NULL UNIQUE,
      endereco_mac TEXT UNIQUE,
      porta_comunicacao INTEGER DEFAULT 4370,
      timezone TEXT DEFAULT 'Africa/Luanda',
      meta_json TEXT,
      status TEXT CHECK(status IN ('ativo', 'inativo', 'offline', 'erro', 'manutencao')) DEFAULT 'inativo',
      ultima_conexao DATETIME,
      tentativas_falha INTEGER DEFAULT 0,
      created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
      updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
    );
CREATE TABLE device_users (
      id INTEGER PRIMARY KEY AUTOINCREMENT,

      user_id INTEGER NOT NULL,
      device_id TEXT NOT NULL,

      -- ID do usuário DENTRO do dispositivo biométrico
      device_user_id INTEGER NOT NULL,

      biometric_template TEXT,

      ativo INTEGER DEFAULT 1,

      created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
      updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,

      -- Garantias de integridade
      UNIQUE (device_id, device_user_id),
      UNIQUE (device_id, user_id),

      FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE CASCADE,

      FOREIGN KEY (device_id)
        REFERENCES devices(id)
        ON DELETE CASCADE
    );
CREATE TABLE device_collection_history (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      device_id TEXT NOT NULL,
      collection_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      logs_collected INTEGER NOT NULL,
      logs_processed INTEGER DEFAULT 0,
      logs_failed INTEGER DEFAULT 0,
      status TEXT CHECK(status IN ('success', 'failed', 'partial')) NOT NULL,
      error_message TEXT NULL,
      duration_ms INTEGER NULL,
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE
    );
CREATE TABLE raw_attendance_logs (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      device_id TEXT NOT NULL,
      user_id TEXT NOT NULL,
      timestamp TEXT NOT NULL,
      raw_payload TEXT NOT NULL,
      event_hash TEXT NOT NULL UNIQUE,
      recebido_em DATETIME DEFAULT CURRENT_TIMESTAMP,
      processado INTEGER DEFAULT 0 CHECK(processado IN (-1, 0, 1)),
      processed_at DATETIME,
      error_message TEXT,
      FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE
    );
CREATE TABLE daily_attendance_events (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      user_id INTEGER NOT NULL,
      device_id TEXT,
      data DATE NOT NULL,
      ordem INTEGER NOT NULL,
      tipo_evento INTEGER NOT NULL CHECK(tipo_evento IN (0, 1)),
      hora TIME NOT NULL,
      
      -- 🆕 RASTREABILIDADE DO EVENTO ORIGINAL
      event_hash TEXT,
      raw_payload TEXT,
      
      -- CLASSIFICAÇÃO DE INTERVALO
      intervalo_tipo TEXT CHECK(intervalo_tipo IN ('ESCALA', 'INDIVIDUAL', 'HORA_EXTRA', 'PADRAO', 'ORFA')),
      intervalo_id INTEGER,
      tipo_atribuicao TEXT CHECK(tipo_atribuicao IN ('exato', 'margem', 'proximidade', 'orfa')),
      observacao_classificacao TEXT,
      
      -- TIPO DE REGISTRO
      tipo_registro TEXT DEFAULT 'real' CHECK(tipo_registro IN ('real', 'inferida', 'manual')),
      
      source_event_id INTEGER,
      anotacao TEXT,
      created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
      
      FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
      FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE SET NULL,
      FOREIGN KEY (source_event_id) REFERENCES raw_attendance_logs(id) ON DELETE SET NULL
    );
CREATE TABLE attendance_padrao (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        data DATE NOT NULL,
        hora_entrada TIME,
        hora_saida TIME,
        status_entrada TEXT CHECK(status_entrada IN ('no_prazo', 'atrasado', 'super_atraso', 'faltou')) DEFAULT 'faltou',
        minutos_atraso INTEGER DEFAULT 0,
        horas_trabalhadas REAL DEFAULT 0,
        observacoes TEXT,
        
        -- 🆕 NOVA LÓGICA
        picagens_intermediarias TEXT,
        flag_multiplas_picagens INTEGER DEFAULT 0 CHECK(flag_multiplas_picagens IN (0,1)),
        
        -- FLAGS DE CONTROLE
        flag_entrada_inferida INTEGER DEFAULT 0 CHECK(flag_entrada_inferida IN (0,1)),
        flag_saida_inferida INTEGER DEFAULT 0 CHECK(flag_saida_inferida IN (0,1)),
        flag_incompleto INTEGER DEFAULT 0 CHECK(flag_incompleto IN (0,1)),
        
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
        UNIQUE(user_id, data)
      );
CREATE TABLE attendance_escalas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_escala_id INTEGER NOT NULL,
        usuario_id INTEGER NOT NULL,
        escala_id INTEGER NOT NULL,
        data DATE NOT NULL,
        hora_entrada TIME,
        hora_saida TIME,
        status_entrada TEXT CHECK(status_entrada IN ('no_prazo', 'atrasado', 'super_atraso', 'faltou')) DEFAULT 'faltou',
        minutos_atraso INTEGER DEFAULT 0,
        horas_trabalhadas REAL DEFAULT 0,
        observacoes TEXT,
        
        -- 🆕 NOVA LÓGICA
        picagens_intermediarias TEXT,
        flag_multiplas_picagens INTEGER DEFAULT 0 CHECK(flag_multiplas_picagens IN (0,1)),
        
        -- FLAGS DE CONTROLE
        flag_entrada_inferida INTEGER DEFAULT 0 CHECK(flag_entrada_inferida IN (0,1)),
        flag_saida_inferida INTEGER DEFAULT 0 CHECK(flag_saida_inferida IN (0,1)),
        flag_incompleto INTEGER DEFAULT 0 CHECK(flag_incompleto IN (0,1)),
        
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP, turno_encerrado INTEGER DEFAULT 0 CHECK(turno_encerrado IN (0,1)), data_hora_encerramento TEXT, turno_data_inicio TEXT,
        
        FOREIGN KEY (user_escala_id) REFERENCES user_escalas(id) ON DELETE CASCADE,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (escala_id) REFERENCES escalas(id) ON DELETE CASCADE,
        UNIQUE(usuario_id, escala_id, data)
      );
CREATE TABLE attendance_horas_extras (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        hora_extra_usuario_id INTEGER NOT NULL,
        usuario_id INTEGER NOT NULL,
        hora_extra_id INTEGER NOT NULL,
        data DATE NOT NULL,
        hora_entrada TIME,
        hora_saida TIME,
        status_entrada TEXT CHECK(status_entrada IN ('no_prazo', 'atrasado', 'faltou')) DEFAULT 'faltou',
        minutos_atraso INTEGER DEFAULT 0,
        horas_trabalhadas REAL DEFAULT 0,
        observacoes TEXT,
        
        -- 🆕 NOVA LÓGICA
        picagens_intermediarias TEXT,
        flag_multiplas_picagens INTEGER DEFAULT 0 CHECK(flag_multiplas_picagens IN (0,1)),
        
        -- FLAGS DE CONTROLE
        flag_entrada_inferida INTEGER DEFAULT 0 CHECK(flag_entrada_inferida IN (0,1)),
        flag_saida_inferida INTEGER DEFAULT 0 CHECK(flag_saida_inferida IN (0,1)),
        flag_incompleto INTEGER DEFAULT 0 CHECK(flag_incompleto IN (0,1)),
        
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        
        FOREIGN KEY (hora_extra_usuario_id) REFERENCES horas_extras_usuarios(id) ON DELETE CASCADE,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (hora_extra_id) REFERENCES horas_extras(id) ON DELETE CASCADE,
        UNIQUE(usuario_id, hora_extra_id, data)
      );
CREATE TABLE picadas_orfas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        data DATE NOT NULL,
        hora TIME NOT NULL,
        device_id TEXT,
        daily_event_id INTEGER,
        motivo TEXT,
        resolvido INTEGER DEFAULT 0 CHECK(resolvido IN (0,1)),
        resolucao TEXT,
        resolvido_por INTEGER,
        resolvido_em DATETIME,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE SET NULL,
        FOREIGN KEY (daily_event_id) REFERENCES daily_attendance_events(id) ON DELETE SET NULL,
        FOREIGN KEY (resolvido_por) REFERENCES users(id) ON DELETE SET NULL
      );
CREATE TABLE ausencias (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        usuario_id INTEGER NOT NULL,
        data_inicio DATE NOT NULL,
        data_fim DATE NOT NULL,
        motivo TEXT CHECK(motivo IN ('ferias', 'licenca_medica', 'assunto_pessoal', 'luto', 'doenca', 'dispensa', 'outro')) NOT NULL,
        descricao TEXT,
        status TEXT CHECK(status IN ('aprovada', 'pendente', 'rejeitada')) DEFAULT 'pendente',
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        deletado_em DATETIME,
        deletado_por INTEGER,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (deletado_por) REFERENCES users(id) ON DELETE SET NULL
      );
CREATE TABLE faltas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        usuario_id INTEGER NOT NULL,
        data_falta DATE NOT NULL,
        motivo TEXT,
        observacoes TEXT,
        status TEXT CHECK(status IN ('justificada', 'pendente', 'nao_justificada')) DEFAULT 'pendente',
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE
      );
CREATE TABLE justificativas (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        falta_id INTEGER NOT NULL,
        usuario_id INTEGER NOT NULL,
        data_falta DATE NOT NULL,
        motivo TEXT CHECK(motivo IN (
          'emergencia_familiar',
          'consulta',
          'problema_transporte',
          'doenca',
          'outro'
        )) NOT NULL,
        descricao TEXT,
        pdf_path TEXT,
        verificada INTEGER DEFAULT 0 CHECK(verificada IN (0,1)),
        status_avaliacao TEXT CHECK(status_avaliacao IN ('pendente', 'aprovada', 'rejeitada')) DEFAULT 'pendente',
        avaliada_por INTEGER,
        avaliada_em DATETIME,
        observacoes_avaliacao TEXT,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (falta_id) REFERENCES faltas(id) ON DELETE CASCADE,
        FOREIGN KEY (usuario_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (avaliada_por) REFERENCES users(id) ON DELETE SET NULL
      );
CREATE TABLE user_devices (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        device_id TEXT NOT NULL,
        device_user_id INTEGER NOT NULL,
        biometric_template TEXT,
        sync_status TEXT CHECK(sync_status IN ('synced', 'pending', 'failed', 'deleted')) DEFAULT 'pending',
        last_sync_at DATETIME,
        sync_error TEXT,
        is_active INTEGER DEFAULT 1 CHECK(is_active IN (0,1)),
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
        UNIQUE(user_id, device_id)
      );
CREATE TABLE notifications (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        type TEXT NOT NULL CHECK(type IN ('success', 'warning', 'error', 'info')) DEFAULT 'info',
        title TEXT NOT NULL,
        message TEXT NOT NULL,
        user_id INTEGER,
        department_id INTEGER,
        is_global INTEGER DEFAULT 0 CHECK(is_global IN (0,1)),
        is_read INTEGER DEFAULT 0 CHECK(is_read IN (0,1)),
        is_new INTEGER DEFAULT 1 CHECK(is_new IN (0,1)),
        priority TEXT CHECK(priority IN ('low', 'medium', 'high', 'urgent')) DEFAULT 'medium',
        action_url TEXT,
        metadata_json TEXT,
        expires_at DATETIME,
        created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
        read_at DATETIME,
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
        FOREIGN KEY (department_id) REFERENCES departamentos(id) ON DELETE SET NULL
      );
CREATE TABLE orphan_logs (
      -- ═══════════════════════════════════════════════════════
      -- IDENTIFICAÇÃO ÚNICA
      -- ════════════���══════════════════════════════════════════
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      event_hash TEXT NOT NULL UNIQUE,
      
      -- ═══════════════════════════════════════════════════════
      -- DADOS DO LOG ORIGINAL (PRESERVAR TUDO)
      -- ═══════════════════════════════════════════════════════
      device_id TEXT NOT NULL,
      device_user_id INTEGER NOT NULL,
      user_id INTEGER,
      timestamp TEXT NOT NULL,
      raw_payload TEXT NOT NULL,
      
      -- ═══════════════════════════════════════════════════════
      -- CONTROLE DE RETRY (BACKOFF EXPONENCIAL)
      -- ═══════════════════════════════════════════════════════
      retry_count INTEGER DEFAULT 0,
      max_retries INTEGER DEFAULT 10,
      next_retry_at TEXT NOT NULL,
      last_retry_at TEXT,
      
      -- ═══════════════════════════════════════════════════════
      -- DIAGNÓSTICO E RASTREABILIDADE
      -- ═══════════════════════════════════════════════════════
      reason TEXT NOT NULL CHECK(reason IN (
        'user_not_found',
        'user_mapping_missing',
        'validation_error',
        'server_error',
        'timeout',
        'unknown'
      )),
      last_http_status INTEGER,
      last_error_message TEXT,
      retry_history TEXT,
      
      -- ═══════════════════════════════════════════════════════
      -- TIMESTAMPS (AUDITORIA)
      -- ═══════════════════════════════════════════════════════
      created_at TEXT NOT NULL DEFAULT (datetime('now')),
      resolved_at TEXT,
      
      -- ═══════════════════════════════════════════════════════
      -- FOREIGN KEYS (INTEGRIDADE REFERENCIAL)
      -- ═══════════════════════════════════════════════════════
      FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE,
      FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL
    );
CREATE TABLE agent_outbox (
      event_hash TEXT PRIMARY KEY,
      device_id TEXT NOT NULL,
      payload TEXT NOT NULL,
      created_at TEXT NOT NULL,
      FOREIGN KEY (device_id) REFERENCES devices(id) ON DELETE CASCADE
    );
CREATE TRIGGER trg_attendance_he_calc
      AFTER UPDATE ON attendance_horas_extras
      WHEN NEW.hora_entrada IS NOT NULL AND NEW.hora_saida IS NOT NULL
      BEGIN
        UPDATE attendance_horas_extras
        SET horas_trabalhadas = ROUND(
          (julianday(datetime(data || ' ' || hora_saida)) - 
           julianday(datetime(data || ' ' || hora_entrada))) * 24, 2
        )
        WHERE id = NEW.id;
      END;
CREATE TRIGGER trg_attendance_escalas_calc
      AFTER UPDATE ON attendance_escalas
      WHEN NEW.hora_entrada IS NOT NULL AND NEW. hora_saida IS NOT NULL
      BEGIN
        UPDATE attendance_escalas
        SET horas_trabalhadas = ROUND(
          (julianday(datetime(data || ' ' || hora_saida)) - 
           julianday(datetime(data || ' ' || hora_entrada))) * 24, 2
        )
        WHERE id = NEW.id;
      END;
CREATE TRIGGER trg_attendance_padrao_calc
      AFTER UPDATE ON attendance_padrao
      WHEN NEW.hora_entrada IS NOT NULL AND NEW.hora_saida IS NOT NULL
      BEGIN
        UPDATE attendance_padrao
        SET horas_trabalhadas = ROUND(
          (julianday(datetime(data || ' ' || hora_saida)) - 
           julianday(datetime(data || ' ' || hora_entrada))) * 24, 2
        )
        WHERE id = NEW.id;
      END;
CREATE TRIGGER trg_ausencia_aprovada
      AFTER UPDATE ON ausencias
      WHEN NEW.status = 'aprovada' AND OLD.status != 'aprovada'
      BEGIN
        UPDATE users
        SET estado_conta = CASE WHEN NEW.motivo = 'ferias' THEN 'ferias' ELSE 'ausente' END
        WHERE id = NEW.usuario_id;
      END;
CREATE TRIGGER trg_ausencia_rejeitada
      AFTER UPDATE ON ausencias
      WHEN NEW.status = 'rejeitada' AND OLD.status = 'aprovada'
      BEGIN
        UPDATE users
        SET estado_conta = 'ativa'
        WHERE id = NEW. usuario_id
        AND NOT EXISTS (
          SELECT 1 FROM ausencias 
          WHERE usuario_id = NEW.usuario_id AND status = 'aprovada'
          AND date('now') BETWEEN data_inicio AND data_fim
        );
      END;
CREATE TRIGGER trg_escalas_turno_noturno_insert
        AFTER INSERT ON escalas
        BEGIN
          UPDATE escalas 
          SET is_turno_noturno = CASE 
            WHEN TIME(NEW.horario_fim) < TIME(NEW.horario_inicio) THEN 1 
            ELSE 0 
          END
          WHERE id = NEW.id;
        END;
CREATE TRIGGER trg_escalas_turno_noturno_update
        AFTER UPDATE OF horario_inicio, horario_fim ON escalas
        BEGIN
          UPDATE escalas 
          SET is_turno_noturno = CASE 
            WHEN TIME(NEW. horario_fim) < TIME(NEW.horario_inicio) THEN 1 
            ELSE 0 
          END
          WHERE id = NEW.id;
        END;
CREATE INDEX idx_escalas_turno_noturno ON escalas(is_turno_noturno);
CREATE INDEX idx_attendance_escalas_turno_encerrado ON attendance_escalas(usuario_id, turno_encerrado, data);
CREATE INDEX idx_attendance_escalas_turno_inicio ON attendance_escalas(turno_data_inicio);
CREATE INDEX idx_attendance_escalas_escala_turno ON attendance_escalas(escala_id, turno_encerrado);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_biometric_template ON users(biometric_template);
CREATE INDEX idx_user_escalas_user ON user_escalas(user_id);
CREATE INDEX idx_user_escalas_datas ON user_escalas(data_inicio, data_fim);
CREATE INDEX idx_user_escalas_adicionado_por ON user_escalas(adicionado_por);
CREATE INDEX idx_horas_extras_data ON horas_extras(data);
CREATE INDEX idx_he_usuarios_usuario ON horas_extras_usuarios(usuario_id);
CREATE INDEX idx_daily_events_user_data ON daily_attendance_events(user_id, data);
CREATE INDEX idx_daily_events_intervalo ON daily_attendance_events(intervalo_tipo, intervalo_id);
CREATE INDEX idx_daily_events_tipo_registro ON daily_attendance_events(tipo_registro);
CREATE INDEX idx_attendance_padrao_user_data ON attendance_padrao(user_id, data);
CREATE INDEX idx_attendance_padrao_flags ON attendance_padrao(flag_saida_inferida, flag_incompleto);
CREATE INDEX idx_attendance_padrao_multiplas ON attendance_padrao(flag_multiplas_picagens);
CREATE INDEX idx_attendance_escalas_user_data ON attendance_escalas(usuario_id, data);
CREATE INDEX idx_attendance_escalas_escala ON attendance_escalas(escala_id);
CREATE INDEX idx_attendance_escalas_multiplas ON attendance_escalas(flag_multiplas_picagens);
CREATE INDEX idx_attendance_he_user_data ON attendance_horas_extras(usuario_id, data);
CREATE INDEX idx_attendance_he_hora_extra ON attendance_horas_extras(hora_extra_id);
CREATE INDEX idx_attendance_he_multiplas ON attendance_horas_extras(flag_multiplas_picagens);
CREATE INDEX idx_picadas_orfas_user_data ON picadas_orfas(user_id, data);
CREATE INDEX idx_picadas_orfas_resolvido ON picadas_orfas(resolvido);
CREATE INDEX idx_notifications_user_read ON notifications(user_id, is_read);
CREATE INDEX idx_notifications_user_new ON notifications(user_id, is_new, created_at DESC);
CREATE INDEX idx_notifications_global_new ON notifications(is_global, is_new, created_at DESC);
CREATE INDEX idx_device_collection_device ON device_collection_history(device_id);
CREATE INDEX idx_device_collection_time ON device_collection_history(collection_time DESC);
CREATE INDEX idx_device_collection_status ON device_collection_history(status);
CREATE INDEX idx_raw_logs_device_received ON raw_attendance_logs(device_id, recebido_em DESC);
CREATE INDEX idx_daily_events_device_data ON daily_attendance_events(device_id, data DESC);
CREATE INDEX idx_daily_events_created ON daily_attendance_events(created_at DESC);
CREATE INDEX idx_orphan_logs_next_retry 
    ON orphan_logs(next_retry_at) 
    WHERE resolved_at IS NULL
  ;
CREATE INDEX idx_orphan_logs_device_user 
    ON orphan_logs(device_id, device_user_id)
  ;
CREATE INDEX idx_orphan_logs_user 
    ON orphan_logs(user_id)
  ;
CREATE INDEX idx_orphan_logs_reason 
    ON orphan_logs(reason)
  ;
CREATE INDEX idx_orphan_logs_status 
    ON orphan_logs(retry_count, resolved_at)
  ;
CREATE INDEX idx_orphan_logs_event_hash 
    ON orphan_logs(event_hash)
  ;
CREATE INDEX idx_orphan_logs_created 
    ON orphan_logs(created_at DESC)
  ;
CREATE INDEX idx_orphan_logs_dlq 
    ON orphan_logs(retry_count, max_retries) 
    WHERE resolved_at IS NULL AND retry_count >= max_retries
  ;
CREATE VIEW attendance AS
      SELECT 
        'PADRAO_' || id as id,
        user_id,
        data,
        hora_entrada,
        hora_saida,
        status_entrada,
        minutos_atraso,
        horas_trabalhadas,
        observacoes,
        'PADRAO' as horario_fonte,
        NULL as horario_fonte_id,
        picagens_intermediarias,
        flag_multiplas_picagens,
        flag_entrada_inferida,
        flag_saida_inferida,
        flag_incompleto,
        created_at,
        updated_at
      FROM attendance_padrao

      UNION ALL

      SELECT 
        'ESCALA_' || id as id,
        usuario_id as user_id,
        data,
        hora_entrada,
        hora_saida,
        status_entrada,
        minutos_atraso,
        horas_trabalhadas,
        observacoes,
        'ESCALA' as horario_fonte,
        escala_id as horario_fonte_id,
        picagens_intermediarias,
        flag_multiplas_picagens,
        flag_entrada_inferida,
        flag_saida_inferida,
        flag_incompleto,
        created_at,
        updated_at
      FROM attendance_escalas

      UNION ALL

      SELECT 
        'HE_' || id as id,
        usuario_id as user_id,
        data,
        hora_entrada,
        hora_saida,
        status_entrada,
        minutos_atraso,
        horas_trabalhadas,
        observacoes,
        'HORA_EXTRA' as horario_fonte,
        hora_extra_id as horario_fonte_id,
        picagens_intermediarias,
        flag_multiplas_picagens,
        flag_entrada_inferida,
        flag_saida_inferida,
        flag_incompleto,
        created_at,
        updated_at
      FROM attendance_horas_extras
/* attendance(id,user_id,data,hora_entrada,hora_saida,status_entrada,minutos_atraso,horas_trabalhadas,observacoes,horario_fonte,horario_fonte_id,picagens_intermediarias,flag_multiplas_picagens,flag_entrada_inferida,flag_saida_inferida,flag_incompleto,created_at,updated_at) */;
bssc@bssc-VirtualBox:~$ # 2. Ver o que o backend Node.js usa (ORM? queries raw?)
find /opt/BSSC -name "*.ts" -o -name "*.js" | xargs grep -l "sqlite\|bssc.db\|Database" 2>/dev/null | head -20
/opt/BSSC/resources/backend/dist/database/database.path.js
/opt/BSSC/resources/backend/dist/app.module.js
/opt/BSSC/resources/backend/dist/users/users.repository.js
/opt/BSSC/resources/backend/dist/users/users.module.js
/opt/BSSC/resources/backend/dist/users/users.service.js
/opt/BSSC/resources/backend/dist/users/users.service.d.ts
/opt/BSSC/resources/backend/dist/users/users.repository.d.ts
/opt/BSSC/resources/backend/dist/attendance-padrao/attendance-padrao.repository.js
/opt/BSSC/resources/backend/dist/attendance-padrao/attendance-padrao.module.js
/opt/BSSC/resources/backend/dist/attendance-padrao/processors/padrao-processor.service.d.ts
/opt/BSSC/resources/backend/dist/attendance-padrao/processors/padrao-processor.service.js
/opt/BSSC/resources/backend/dist/attendance-padrao/attendance-padrao.repository.d.ts
/opt/BSSC/resources/backend/dist/attendance-escalas/processors/escalas-processor.service.d.ts
/opt/BSSC/resources/backend/dist/attendance-escalas/processors/escalas-processor.service.js
/opt/BSSC/resources/backend/dist/attendance-escalas/services/schedule-resolver.service.d.ts
/opt/BSSC/resources/backend/dist/attendance-escalas/services/absence-detector.service.d.ts
/opt/BSSC/resources/backend/dist/attendance-escalas/services/schedule-resolver.service.js
/opt/BSSC/resources/backend/dist/attendance-escalas/services/absence-detector.service.js
/opt/BSSC/resources/backend/dist/attendance-escalas/attendance-escalas.repository.js
/opt/BSSC/resources/backend/dist/attendance-escalas/attendance-escalas.repository.d.ts
bssc@bssc-VirtualBox:~$ # 3. Ver se há algum ORM configurado (Prisma, TypeORM, etc.)
cat /opt/BSSC/package.json 2>/dev/null || find /opt/BSSC -name "package.json" -not -path "*/node_modules/*" | head -5
/opt/BSSC/resources/backend/package.json
bssc@bssc-VirtualBox:~$ # 4. Ver se PostgreSQL já está instalado
psql --version 2>/dev/null && pg_isready 2>/dev/null
psql (PostgreSQL) 16.11 (Ubuntu 16.11-0ubuntu0.24.04.1)
/var/run/postgresql:5432 - accepting connections
bssc@bssc-VirtualBox:~$ # Ver como o backend se conecta ao SQLite
cat /opt/BSSC/resources/backend/dist/database/database.path.js
"use strict";
var __createBinding = (this && this.__createBinding) || (Object.create ? (function(o, m, k, k2) {
    if (k2 === undefined) k2 = k;
    var desc = Object.getOwnPropertyDescriptor(m, k);
    if (!desc || ("get" in desc ? !m.__esModule : desc.writable || desc.configurable)) {
      desc = { enumerable: true, get: function() { return m[k]; } };
    }
    Object.defineProperty(o, k2, desc);
}) : (function(o, m, k, k2) {
    if (k2 === undefined) k2 = k;
    o[k2] = m[k];
}));
var __setModuleDefault = (this && this.__setModuleDefault) || (Object.create ? (function(o, v) {
    Object.defineProperty(o, "default", { enumerable: true, value: v });
}) : function(o, v) {
    o["default"] = v;
});
var __importStar = (this && this.__importStar) || (function () {
    var ownKeys = function(o) {
        ownKeys = Object.getOwnPropertyNames || function (o) {
            var ar = [];
            for (var k in o) if (Object.prototype.hasOwnProperty.call(o, k)) ar[ar.length] = k;
            return ar;
        };
        return ownKeys(o);
    };
    return function (mod) {
        if (mod && mod.__esModule) return mod;
        var result = {};
        if (mod != null) for (var k = ownKeys(mod), i = 0; i < k.length; i++) if (k[i] !== "default") __createBinding(result, mod, k[i]);
        __setModuleDefault(result, mod);
        return result;
    };
})();
Object.defineProperty(exports, "__esModule", { value: true });
exports.BACKUP_DIR = exports.DATABASE_PATH = void 0;
exports.loadConfig = loadConfig;
exports.createBackup = createBackup;
const path_1 = require("path");
const fs_1 = require("fs");
const CryptoJS = __importStar(require("crypto-js"));
const SECRET_KEY = 'BSSC_2025_ULTRA_SECRET_KEY_32B';
function encrypt(data) {
    const jsonStr = typeof data === 'string' ? data : JSON.stringify(data, null, 2);
    return CryptoJS.AES.encrypt(jsonStr, SECRET_KEY).toString();
}
function decrypt(encryptedData) {
    try {
        const bytes = CryptoJS.AES.decrypt(encryptedData, SECRET_KEY);
        const decryptedStr = bytes.toString(CryptoJS.enc.Utf8);
        if (!decryptedStr) {
            throw new Error('Falha na descriptografia');
        }
        try {
            return JSON.parse(decryptedStr);
        }
        catch {
            return decryptedStr;
        }
    }
    catch (error) {
        console.error('❌ Erro ao descriptografar:', error.message);
        return null;
    }
}
const BSSC_CONFIG_DIR = (0, path_1.join)(require('os').homedir(), '.config', 'BSSC');
exports.DATABASE_PATH = (0, path_1.join)(BSSC_CONFIG_DIR, 'bssc.db');
const ENCRYPTED_ENV_PATH = (0, path_1.join)(BSSC_CONFIG_DIR, '.env.enc');
exports.BACKUP_DIR = (0, path_1.join)(BSSC_CONFIG_DIR, 'backups');
const LUANDA_TIMEZONE = 'Africa/Luanda';
const MIN_BACKUP_SIZE = 1024;
const DEFAULT_CONFIG = {
    DATABASE_PATH: exports.DATABASE_PATH,
    NEST_BASE_URL: 'http://localhost:3001',
    NEST_EVENTS_ENDPOINT: '/integrations/biometric/events',
    NEST_API_KEY: 'weth_biometric_secret_2025',
    NEST_TIMEOUT: '30',
    PORT: '3001',
    NODE_ENV: 'production',
    DB_TIMEOUT: '30',
    MAX_WORKERS: '50',
    POLLING_INTERVAL_SEC: '30',
    DEVICE_TIMEOUT_SEC: '5',
    BUFFER_MAX_SIZE: '10000',
    BUFFER_DROP_POLICY: 'oldest',
    BATCH_SIZE: '500',
    BATCH_TIMEOUT_SEC: '5.0',
    BATCH_MAX_WAIT_SEC: '10.0',
    ASYNC_MAX_CONNECTIONS: '20',
    ASYNC_TIMEOUT_SEC: '30',
    ASYNC_ENABLE_COMPRESSION: 'true',
    ASYNC_RETRY_ATTEMPTS: '3',
    ASYNC_RETRY_DELAY_SEC: '2.0',
    CIRCUIT_BREAKER_THRESHOLD: '5',
    CIRCUIT_BREAKER_TIMEOUT: '60',
    RETRY_MAX_ATTEMPTS: '3',
    RETRY_BACKOFF_BASE: '2',
    LOG_LEVEL: 'INFO',
    LOG_TO_FILE: 'false',
    LOG_FILE_PATH: (0, path_1.join)(BSSC_CONFIG_DIR, 'logs', 'backend.log'),
    LOG_JSON_FORMAT: 'false',
    HASH_ALGORITHM: 'sha256',
    ENCRYPT_PAYLOADS: 'false',
    ENCRYPTION_KEY: 'your-32-char-key-here-change-me',
};
function ensureConfigDir() {
    try {
        if (!(0, fs_1.existsSync)(BSSC_CONFIG_DIR)) {
            (0, fs_1.mkdirSync)(BSSC_CONFIG_DIR, { recursive: true });
            console.log(`   📁 Diretório criado: ${BSSC_CONFIG_DIR}`);
        }
        if (!(0, fs_1.existsSync)(exports.BACKUP_DIR)) {
            (0, fs_1.mkdirSync)(exports.BACKUP_DIR, { recursive: true });
            console.log(`   📁 Diretório de backups criado: ${exports.BACKUP_DIR}`);
        }
        const logsDir = (0, path_1.dirname)(DEFAULT_CONFIG.LOG_FILE_PATH);
        if (!(0, fs_1.existsSync)(logsDir)) {
            (0, fs_1.mkdirSync)(logsDir, { recursive: true });
        }
    }
    catch (error) {
        console.error(`   ❌ Falha crítica: não foi possível criar diretórios em ${BSSC_CONFIG_DIR}`);
        console.error(`   Motivo: ${error.message}`);
        throw error;
    }
}
function migrateOldData() {
    const oldDir = '/var/lib/bssc';
    if (!(0, fs_1.existsSync)(oldDir)) {
        return;
    }
    console.log(`   🔄 Detectado diretório antigo: ${oldDir}`);
    const oldEnvPath = (0, path_1.join)(oldDir, '.env.enc');
    if ((0, fs_1.existsSync)(oldEnvPath) && !(0, fs_1.existsSync)(ENCRYPTED_ENV_PATH)) {
        try {
            (0, fs_1.copyFileSync)(oldEnvPath, ENCRYPTED_ENV_PATH);
            console.log(`   ✅ .env.enc migrado`);
        }
        catch (err) {
            console.warn(`   ⚠️ Falha ao migrar .env.enc: ${err}`);
        }
    }
    const oldDbPath = (0, path_1.join)(oldDir, 'bssc.db');
    if ((0, fs_1.existsSync)(oldDbPath) && !(0, fs_1.existsSync)(exports.DATABASE_PATH)) {
        try {
            (0, fs_1.copyFileSync)(oldDbPath, exports.DATABASE_PATH);
            console.log(`   ✅ bssc.db migrado`);
        }
        catch (err) {
            console.warn(`   ⚠️ Falha ao migrar banco: ${err}`);
        }
    }
    const oldBackupDir = (0, path_1.join)(oldDir, 'backups');
    if ((0, fs_1.existsSync)(oldBackupDir)) {
        try {
            const files = require('fs').readdirSync(oldBackupDir);
            let migratedCount = 0;
            files.forEach((file) => {
                const src = (0, path_1.join)(oldBackupDir, file);
                const dst = (0, path_1.join)(exports.BACKUP_DIR, file);
                if (!(0, fs_1.existsSync)(dst)) {
                    (0, fs_1.copyFileSync)(src, dst);
                    migratedCount++;
                }
            });
            if (migratedCount > 0) {
                console.log(`   ✅ ${migratedCount} backups migrados`);
            }
        }
        catch (err) {
            console.warn(`   ⚠️ Falha ao migrar backups: ${err}`);
        }
    }
}
function updateEncryptedEnv() {
    try {
        console.log(`\n🔐 Sincronizando .env.enc criptografado...`);
        console.log(`   📂 Banco: ${exports.DATABASE_PATH}`);
        console.log(`   🔒 .env.enc: ${ENCRYPTED_ENV_PATH}`);
        ensureConfigDir();
        migrateOldData();
        let config = { ...DEFAULT_CONFIG };
        if ((0, fs_1.existsSync)(ENCRYPTED_ENV_PATH)) {
            try {
                const encryptedData = (0, fs_1.readFileSync)(ENCRYPTED_ENV_PATH, 'utf8');
                const existingConfig = decrypt(encryptedData);
                if (existingConfig) {
                    console.log(`   ✅ .env.enc existente encontrado, mesclando...`);
                    config = { ...config, ...existingConfig };
                }
            }
            catch (error) {
                console.warn(`   ⚠️ Erro ao ler .env.enc existente: ${error.message}`);
            }
        }
        config.DATABASE_PATH = exports.DATABASE_PATH;
        const encrypted = encrypt(config);
        (0, fs_1.writeFileSync)(ENCRYPTED_ENV_PATH, encrypted, 'utf8');
        console.log(`   ✅ .env.enc salvo com sucesso!`);
        console.log(`   🔐 ${Object.keys(config).length} variáveis criptografadas`);
        console.log(`\n   ✅ SINCRONIZAÇÃO CONCLUÍDA!`);
        console.log(`   📂 Banco: ${exports.DATABASE_PATH}`);
        console.log(`   🔒 Config: ${ENCRYPTED_ENV_PATH}\n`);
    }
    catch (error) {
        console.error(`\n   ❌ ERRO ao atualizar .env.enc:`, error.message);
        console.error(`   Stack:`, error.stack);
        throw error;
    }
}
function loadConfig() {
    try {
        if (!(0, fs_1.existsSync)(ENCRYPTED_ENV_PATH)) {
            console.log(`   🆕 .env.enc não encontrado, criando...`);
            updateEncryptedEnv();
        }
        const encryptedData = (0, fs_1.readFileSync)(ENCRYPTED_ENV_PATH, 'utf8');
        const config = decrypt(encryptedData);
        if (!config) {
            throw new Error('Falha ao descriptografar configuração');
        }
        console.log(`   ✅ Configuração carregada: ${Object.keys(config).length} variáveis`);
        return config;
    }
    catch (error) {
        console.error(`   ❌ Erro ao carregar config:`, error.message);
        console.log(`   🔄 Usando configuração padrão...`);
        return DEFAULT_CONFIG;
    }
}
function getLuandaTime() {
    try {
        const now = new Date();
        const luandaTimeString = now.toLocaleString('en-US', {
            timeZone: LUANDA_TIMEZONE,
            year: 'numeric',
            month: '2-digit',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit',
            hour12: false
        });
        return new Date(luandaTimeString);
    }
    catch (error) {
        console.error(`❌ Erro ao obter horário de Luanda:`, error.message);
        return new Date();
    }
}
function formatLuandaTime(date) {
    try {
        const year = date.getFullYear();
        const month = String(date.getMonth() + 1).padStart(2, '0');
        const day = String(date.getDate()).padStart(2, '0');
        const hours = String(date.getHours()).padStart(2, '0');
        const minutes = String(date.getMinutes()).padStart(2, '0');
        const seconds = String(date.getSeconds()).padStart(2, '0');
        return `${day}/${month}/${year} ${hours}:${minutes}:${seconds}`;
    }
    catch (error) {
        console.error(`❌ Erro ao formatar horário:`, error.message);
        return date.toLocaleString();
    }
}
function getLuandaTimestamp() {
    try {
        const luandaTime = getLuandaTime();
        const year = luandaTime.getFullYear();
        const month = String(luandaTime.getMonth() + 1).padStart(2, '0');
        const day = String(luandaTime.getDate()).padStart(2, '0');
        const hours = String(luandaTime.getHours()).padStart(2, '0');
        const minutes = String(luandaTime.getMinutes()).padStart(2, '0');
        const seconds = String(luandaTime.getSeconds()).padStart(2, '0');
        const milliseconds = String(luandaTime.getMilliseconds()).padStart(3, '0');
        return `${year}-${month}-${day}T${hours}-${minutes}-${seconds}.${milliseconds}Z`;
    }
    catch (error) {
        console.error(`❌ Erro ao gerar timestamp:`, error.message);
        const now = new Date();
        return now.toISOString().replace(/:/g, '-').replace(/\.\d+Z/, 'Z');
    }
}
function isValidSQLiteFile(filePath) {
    try {
        const buffer = Buffer.alloc(16);
        const fd = (0, fs_1.openSync)(filePath, 'r');
        (0, fs_1.readSync)(fd, buffer, 0, 16, 0);
        (0, fs_1.closeSync)(fd);
        const header = buffer.toString('utf-8', 0, 15);
        return header === 'SQLite format 3';
    }
    catch (error) {
        console.error(`❌ Erro ao validar SQLite:`, error.message);
        return false;
    }
}
function formatBytes(bytes) {
    if (bytes === 0)
        return '0 Bytes';
    const k = 1024;
    const sizes = ['Bytes', 'KB', 'MB', 'GB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));
    return Math.round((bytes / Math.pow(k, i)) * 100) / 100 + ' ' + sizes[i];
}
function createBackup() {
    console.log(`\n🔄 Iniciando backup...`);
    try {
        if (!(0, fs_1.existsSync)(exports.DATABASE_PATH)) {
            console.warn(`⚠️ Banco não encontrado: ${exports.DATABASE_PATH}`);
            return;
        }
        const dbStats = (0, fs_1.statSync)(exports.DATABASE_PATH);
        const dbSize = dbStats.size;
        console.log(`   📊 Tamanho: ${formatBytes(dbSize)}`);
        if (dbSize === 0) {
            console.error(`   ❌ Banco vazio (0 bytes)`);
            return;
        }
        if (dbSize < MIN_BACKUP_SIZE) {
            console.warn(`   ⚠️ Banco pequeno: ${formatBytes(dbSize)}`);
        }
        console.log(`   🔍 Validando integridade...`);
        if (!isValidSQLiteFile(exports.DATABASE_PATH)) {
            console.error(`   ❌ Não é SQLite válido`);
            return;
        }
        const timestamp = getLuandaTimestamp();
        const backupFileName = `bssc_backup_${timestamp}_WAT.db`;
        const backupPath = (0, path_1.join)(exports.BACKUP_DIR, backupFileName);
        console.log(`   💾 Copiando...`);
        (0, fs_1.copyFileSync)(exports.DATABASE_PATH, backupPath);
        if (!(0, fs_1.existsSync)(backupPath)) {
            console.error(`   ❌ Falha ao criar backup`);
            return;
        }
        const backupStats = (0, fs_1.statSync)(backupPath);
        const backupSize = backupStats.size;
        if (backupSize === 0) {
            console.error(`   ❌ Backup vazio`);
            return;
        }
        if (backupSize !== dbSize) {
            console.error(`   ❌ Tamanhos diferentes`);
            return;
        }
        console.log(`   🔍 Validando backup...`);
        if (!isValidSQLiteFile(backupPath)) {
            console.error(`   ❌ Backup não é SQLite válido`);
            return;
        }
        const luandaTime = getLuandaTime();
        console.log(`\n   ✅ BACKUP CRIADO COM SUCESSO!`);
        console.log(`   📂 ${backupPath}`);
        console.log(`   📊 ${formatBytes(backupSize)}`);
        console.log(`   🕐 ${formatLuandaTime(luandaTime)} (WAT/UTC+1)\n`);
    }
    catch (error) {
        console.error(`   ❌ Erro:`, error.message);
    }
}
function getTimeUntilBackupTime() {
    try {
        const luandaTime = getLuandaTime();
        const targetTime = new Date(luandaTime);
        targetTime.setHours(13, 15, 0, 0);
        if (luandaTime >= targetTime) {
            targetTime.setDate(targetTime.getDate() + 1);
        }
        const diff = targetTime.getTime() - luandaTime.getTime();
        console.log(`   ⏰ Atual (Luanda): ${formatLuandaTime(luandaTime)}`);
        console.log(`   ⏰ Próximo backup: ${formatLuandaTime(targetTime)}`);
        return diff;
    }
    catch (error) {
        console.error(`❌ Erro ao calcular tempo:`, error.message);
        return 60 * 60 * 1000;
    }
}
function scheduleAutoBackup() {
    try {
        const timeUntilBackup = getTimeUntilBackupTime();
        const luandaTime = getLuandaTime();
        const nextBackupTime = new Date(luandaTime.getTime() + timeUntilBackup);
        console.log(`\n⏰ Backup agendado: ${formatLuandaTime(nextBackupTime)} (WAT/UTC+1)`);
        console.log(`   ⏱️ Em ${Math.floor(timeUntilBackup / 1000 / 60)} minutos\n`);
        setTimeout(() => {
            console.log(`\n⏰ Executando backup agendado...`);
            createBackup();
            setInterval(() => {
                console.log(`\n⏰ Backup diário automático...`);
                createBackup();
            }, 24 * 60 * 60 * 1000);
        }, timeUntilBackup);
    }
    catch (error) {
        console.error(`❌ Erro ao agendar:`, error.message);
    }
}
console.log(`\n🚀 Inicializando BSSC Database System...`);
console.log(`   📂 Diretório: ${BSSC_CONFIG_DIR}`);
console.log(`   💡 Todos os dados ficam no seu diretório de usuário`);
updateEncryptedEnv();
scheduleAutoBackup();
console.log(`✅ Sistema inicializado!\n`);
//# sourceMappingURL=dat# Ver o package.json para confirmar o driver SQLite usadojson para confirmar o driver SQLite usado
cat /opt/BSSC/resources/backend/package.json | grep -A2 -E "sqlite|better-sqlite|sequelize|knex|typeorm"
    "rebuild:better-sqlite3": "npm rebuild better-sqlite3 --runtime=electron --target=$(npx electron --version) --dist-url=https://electronjs.org/headers",
    "postinstall": "electron-rebuild"
  },
--
    "@nestjs/typeorm": "^11.0.0",
    "@nestjs/websockets": "^11.1.7",
    "axios": "^1.13.2",
--
    "better-sqlite3": "^12.5.0",
    "body-parser": "^2.2.1",
    "bull": "^4.16.5",
--
    "typeorm": "^0.3.27"
  },
  "devDependencies": {
bssc@bssc-VirtualBox:~$ grep -n "connect\|sqlite3\|Database" \
  /opt/BSSC/resources/python-service/users-sync/core.py
17:import sqlite3
71:            conn = sqlite3.connect(config.get_database_path(), timeout=30)
72:            conn.row_factory = sqlite3.Row
106:            print(f"[{timestamp}] [ERROR   ] | DeviceInfoCache          | Database error | error={e}")
135:            conn = sqlite3.connect(config.get_database_path(), timeout=30)
236:                conn = sqlite3.connect(config.get_database_path(), timeout=30)
412:                    except sqlite3.IntegrityError as e:
443:                self._log("CRITICAL", "Batch processor connection failed",
511:                zk = conn.connect()
513:                zk.disconnect()
584:def test_database_connection() -> bool:
585:    """Test database connectivity"""
587:        conn = sqlite3.connect(config.get_database_path(), timeout=5)
594:        print(f"[{timestamp}] [ERROR   ] | DatabaseTest             | Connection failed | error={e}")
bssc@bssc-VirtualBox:~$ conn = sqlite3.connect(config.get_database_path(), timeout=30)
conn.execute("PRAGMA journal_mode=WAL")
conn.execute("PRAGMA busy_timeout=30000")  # 30 segundos em ms
bash: syntax error near unexpected token `('
bash: syntax error near unexpected token `"PRAGMA journal_mode=WAL"'
bash: syntax error near unexpected token `"PRAGMA busy_timeout=30000"'
bssc@bssc-VirtualBox:~$ sudo systemctl status bssc-users.service
[sudo] password for bssc: 
● bssc-users.service - BSSC Users Synchronization Service v4.0
     Loaded: loaded (/etc/systemd/system/bssc-users.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-03-24 15:14:10 WAT; 3min 6s ago
   Main PID: 10926 (python3)
     Status: "Initial sync complete, service operational"
      Tasks: 4 (limit: 3795)
     Memory: 24.5M (peak: 32.9M swap: 4.0K swap peak: 4.0K)
        CPU: 1.251s
     CGroup: /system.slice/bssc-users.service
             └─10926 /usr/bin/python3 main.py

Mar 24 15:17:08 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:08.755] [INFO    ] | AlphaSyncEngine           | Phase 1: Parallel device scanning
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.753] [INFO    ] | DeviceUserScanner         | Device scanned successfully | device_id=D>
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.753] [INFO    ] | AlphaSyncEngine           | Phase 1 complete | devices=1 | users=1364>
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.753] [INFO    ] | AlphaSyncEngine           | Phase 2: Cache verification
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.754] [INFO    ] | AlphaSyncEngine           | Phase 2 complete | new_users=0 | elapsed_>
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.754] [INFO    ] | AlphaSyncEngine           | Phase 3: No new users to insert
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.754] [INFO    ] | AlphaSyncEngine           | Phase 4: Device statistics
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.754] [INFO    ] | AlphaSyncEngine           | Device DEV-1774358204207: Synchronized | >
Mar 24 15:17:09 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:09.754] [INFO    ] | AlphaSyncEngine           | Sync cycle complete | devices=1 | elapsed>
Mar 24 15:17:11 bssc-VirtualBox bssc-users[10926]: [2026-03-24 15:17:11.163] [INFO    ] | UserCountMonitor          | Device DEV-1774358204207 (Consultas Exter>
bssc@bssc-VirtualBox:~$ sqlite3 ~/.config/BSSC/bssc.db "PRAGMA journal_mode;"
wal
bssc@bssc-VirtualBox:~$ 
