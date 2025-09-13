Shadow AI Detector™ - Functional Requirements Rule Book
1. Executive Summary
Product Name: Shadow AI Detector™
 Rule Book Version: 1.0
 Document Version: 1.0
 Date: September 12, 2025
 Author: Development Team
1.1 Purpose
This rule book provides detailed implementation guidelines for each functional requirement identified in the Requirements Analysis Document. It serves as the authoritative guide for developers, defining acceptance criteria, validation rules, error handling, and implementation specifications.
1.2 Document Structure
Each functional requirement is documented with:
Detailed implementation specification
Acceptance criteria with test cases
Error handling requirements
Performance benchmarks
Security considerations
Integration patterns
2. Core Detection Engine Rules
2.1 FR-001: Email Communications Scanning
2.1.1 Implementation Specification
// Email scanning service implementation
class EmailScanningService {
  async scanEmailCommunications(tenantId, timeRange) {
    // 1. Fetch emails from configured email providers
    const emails = await this.fetchEmails(tenantId, timeRange);
    
    // 2. Process each email for AI service indicators
    const results = [];
    for (const email of emails) {
      const scanResult = await this.scanEmail(email);
      if (scanResult.hasAIIndicators) {
        results.push(scanResult);
      }
    }
    
    // 3. Store results and trigger alerts if necessary
    await this.storeResults(results);
    await this.evaluateAlerts(results);
    
    return results;
  }
  
  async scanEmail(email) {
    return {
      emailId: email.id,
      userId: email.sender,
      timestamp: email.timestamp,
      hasAIIndicators: await this.detectAIIndicators(email),
      confidence: this.calculateConfidence(email),
      riskScore: this.calculateRiskScore(email),
      evidence: this.extractEvidence(email)
    };
  }
}

2.1.2 Acceptance Criteria
AC-001.1: System shall scan Microsoft 365 email accounts
Email integration connects successfully to Microsoft Graph API
System processes inbox, sent items, and drafts folders
Historical email scanning supports up to 2 years of data
Real-time scanning processes new emails within 15 minutes
AC-001.2: System shall scan Gmail accounts
Gmail API integration authenticated with OAuth 2.0
System processes all email labels including sent mail
Batch processing handles large email volumes (>100K emails)
Rate limiting respects Gmail API quotas
AC-001.3: System shall identify AI service indicators in email content
Detects copy-paste patterns from ChatGPT, Claude, Gemini
Identifies AI service URLs in email bodies and metadata
Recognizes prompt engineering language patterns
Flags unusually formatted responses typical of AI systems
2.1.3 Validation Rules
email_validation_rules:
  content_analysis:
    min_content_length: 50  # Skip very short emails
    max_content_length: 100000  # Limit processing size
    required_fields: [sender, timestamp, subject, body]
    
  ai_detection_patterns:
    chatgpt_indicators:
      - "As an AI language model"
      - "I don't have access to real-time"
      - "I cannot browse the internet"
    
    prompt_patterns:
      - "Act as a [role]"
      - "Please write a [document type]"
      - "Summarize the following"
    
    formatting_indicators:
      - numbered_lists_with_explanations
      - structured_response_format
      - academic_tone_shifts

2.1.4 Error Handling
class EmailScanningErrorHandler {
  async handleEmailScanError(error, email, context) {
    switch (error.type) {
      case 'API_RATE_LIMIT':
        await this.scheduleRetry(email, '15m');
        break;
        
      case 'AUTHENTICATION_FAILED':
        await this.notifyTenantAdmin(context.tenantId, error);
        await this.disableIntegration(context.tenantId, 'email');
        break;
        
      case 'CONTENT_TOO_LARGE':
        await this.logSkippedEmail(email.id, 'content_size_exceeded');
        break;
        
      case 'PARSING_FAILED':
        await this.quarantineEmail(email, error);
        await this.notifyDevTeam(error, email);
        break;
        
      default:
        await this.logUnknownError(error, email);
    }
  }
}

2.1.5 Performance Requirements
Process 10,000 emails per hour per tenant
Memory usage not to exceed 2GB per scanning instance
Database writes batched in groups of 100 results
Cache frequently accessed data (user mappings, rules)
2.2 FR-002: Slack Conversation Monitoring
2.2.1 Implementation Specification
class SlackMonitoringService {
  async monitorSlackConversations(tenantId, channels) {
    // 1. Connect to Slack Enterprise Grid API
    const slackClient = await this.getSlackClient(tenantId);
    
    // 2. Process each channel for AI usage patterns
    const results = [];
    for (const channel of channels) {
      const messages = await slackClient.getChannelHistory(channel.id);
      const scanResults = await this.scanMessages(messages);
      results.push(...scanResults);
    }
    
    // 3. Analyze cross-message patterns
    const correlatedResults = await this.correlateCrossMessage(results);
    
    return correlatedResults;
  }
  
  async scanMessages(messages) {
    return Promise.all(messages.map(async (message) => {
      const aiIndicators = await this.detectAIPatterns(message);
      const contextAnalysis = await this.analyzeContext(message);
      
      return {
        messageId: message.ts,
        channelId: message.channel,
        userId: message.user,
        timestamp: new Date(message.ts * 1000),
        aiIndicators,
        contextAnalysis,
        riskScore: this.calculateMessageRiskScore(message, aiIndicators)
      };
    }));
  }
}

2.2.2 Acceptance Criteria
AC-002.1: System shall monitor public channels
Connects to all public channels in Slack workspace
Processes channel history up to configured retention period
Handles channel creation/deletion events in real-time
Respects channel-level permission settings
AC-002.2: System shall monitor private channels (with permission)
Only accesses private channels with explicit admin approval
Maintains audit log of private channel access
Supports opt-out mechanisms for sensitive channels
Encrypts private channel data with additional security layers
AC-002.3: System shall detect AI usage patterns in conversations
Identifies sudden productivity spikes in message quality
Detects copy-paste patterns from external sources
Recognizes AI-generated response formatting
Analyzes response time patterns inconsistent with human typing
2.2.3 Validation Rules
slack_validation_rules:
  message_filtering:
    min_message_length: 20
    exclude_message_types: [channel_join, channel_leave, file_share]
    exclude_bot_messages: true
    
  ai_pattern_detection:
    response_time_analysis:
      suspicious_speed_threshold: "30_seconds_for_500_chars"
      batch_response_pattern: "multiple_detailed_responses_in_sequence"
    
    content_quality_analysis:
      grammar_improvement_threshold: 0.8
      vocabulary_complexity_jump: 0.7
      formatting_consistency_change: 0.9
    
    external_source_indicators:
      markdown_formatting_sudden_appearance: true
      academic_writing_style_shift: true
      technical_accuracy_improvement: true

2.2.4 Error Handling
class SlackMonitoringErrorHandler {
  async handleSlackError(error, context) {
    const errorActions = {
      'insufficient_scope': async () => {
        await this.requestAdditionalPermissions(context.tenantId);
        await this.notifyAdmin('scope_upgrade_required');
      },
      
      'rate_limited': async () => {
        const retryAfter = error.headers['retry-after'];
        await this.scheduleRetry(context, retryAfter);
      },
      
      'channel_not_found': async () => {
        await this.removeChannelFromMonitoring(context.channelId);
        await this.logChannelRemoval(context.channelId, 'not_found');
      },
      
      'message_too_old': async () => {
        await this.updateChannelSyncCursor(context.channelId);
      }
    };
    
    const handler = errorActions[error.error] || this.handleGenericError;
    await handler();
  }
}

2.3 FR-003: Jira Ticket Analysis
2.3.1 Implementation Specification
class JiraAnalysisService {
  async analyzeJiraTickets(tenantId, projectKeys) {
    // 1. Connect to Jira instance
    const jiraClient = await this.getJiraClient(tenantId);
    
    // 2. Fetch tickets based on configured projects and time range
    const tickets = await this.fetchTickets(jiraClient, projectKeys);
    
    // 3. Analyze each ticket for AI-generated content
    const analysisResults = [];
    for (const ticket of tickets) {
      const analysis = await this.analyzeTicket(ticket);
      if (analysis.hasAIContent) {
        analysisResults.push(analysis);
      }
    }
    
    return analysisResults;
  }
  
  async analyzeTicket(ticket) {
    // Analyze description, comments, and custom fields
    const descriptionAnalysis = await this.analyzeText(ticket.description);
    const commentsAnalysis = await this.analyzeComments(ticket.comments);
    
    return {
      ticketKey: ticket.key,
      projectKey: ticket.projectKey,
      reporter: ticket.reporter,
      assignee: ticket.assignee,
      lastModified: ticket.updated,
      aiContentDetected: {
        description: descriptionAnalysis,
        comments: commentsAnalysis
      },
      riskScore: this.calculateTicketRiskScore(ticket, descriptionAnalysis, commentsAnalysis),
      evidence: this.compileEvidence(ticket, descriptionAnalysis, commentsAnalysis)
    };
  }
}

2.3.2 Acceptance Criteria
AC-003.1: System shall analyze Jira ticket descriptions
Processes ticket descriptions for AI-generated content signatures
Detects sudden quality improvements in writing style
Identifies technical documentation that exceeds user's typical expertise
Flags comprehensive solutions that appear instantly created
AC-003.2: System shall analyze Jira comments
Monitors all comment additions and modifications
Detects copy-paste patterns from external AI services
Analyzes response quality relative to user's historical comments
Identifies batch comment additions with consistent formatting
AC-003.3: System shall support custom field analysis
Processes configured custom fields for AI content
Supports different field types (text, textarea, rich text)
Maintains field-level confidence scoring
Handles custom field schema changes gracefully
2.3.3 Validation Rules
jira_validation_rules:
  ticket_filtering:
    min_description_length: 50
    include_ticket_types: [story, bug, task, epic]
    exclude_system_generated: true
    
  ai_content_detection:
    description_patterns:
      - comprehensive_requirement_documents
      - perfectly_formatted_acceptance_criteria
      - technical_architecture_descriptions
      - detailed_test_cases_beyond_user_skill
    
    comment_patterns:
      - solution_provided_immediately
      - code_snippets_without_explanation
      - detailed_troubleshooting_steps
      - architectural_recommendations
    
  quality_metrics:
    writing_quality_threshold: 0.8
    technical_accuracy_score: 0.9
    completeness_ratio: 0.85

2.4 FR-004: GitHub Commit Analysis
2.4.1 Implementation Specification
class GitHubAnalysisService {
  async analyzeGitHubCommits(tenantId, repositories) {
    // 1. Connect to GitHub Enterprise API
    const githubClient = await this.getGitHubClient(tenantId);
    
    // 2. Process each repository for AI assistance markers
    const results = [];
    for (const repo of repositories) {
      const commits = await this.fetchRecentCommits(githubClient, repo);
      const analysis = await this.analyzeCommits(commits);
      results.push(...analysis);
    }
    
    // 3. Correlate with code quality metrics
    const enhancedResults = await this.enhanceWithCodeMetrics(results);
    
    return enhancedResults;
  }
  
  async analyzeCommits(commits) {
    return Promise.all(commits.map(async (commit) => {
      const codeAnalysis = await this.analyzeCode(commit.files);
      const messageAnalysis = await this.analyzeCommitMessage(commit.message);
      const authorAnalysis = await this.analyzeAuthorPattern(commit.author);
      
      return {
        commitSha: commit.sha,
        repository: commit.repository,
        author: commit.author,
        timestamp: commit.timestamp,
        aiAssistanceIndicators: {
          code: codeAnalysis,
          message: messageAnalysis,
          pattern: authorAnalysis
        },
        riskScore: this.calculateCommitRiskScore(codeAnalysis, messageAnalysis),
        evidence: this.extractCodeEvidence(commit)
      };
    }));
  }
}

2.4.2 Acceptance Criteria
AC-004.1: System shall analyze commit messages for AI patterns
Detects AI-generated commit message formatting
Identifies unusually detailed commit descriptions
Recognizes conventional commit format adoption patterns
Flags commit messages that exceed developer's typical style
AC-004.2: System shall analyze code changes for AI assistance
Detects code patterns typical of AI code generation
Identifies sudden code quality improvements
Recognizes complete function implementations in single commits
Analyzes comment quality and documentation improvements
AC-004.3: System shall detect unusual productivity patterns
Monitors lines of code changes per commit
Detects unusual commit frequency patterns
Identifies complex problem-solving beyond developer's typical scope
Flags repository-wide refactoring in short timeframes
2.4.3 Validation Rules
github_validation_rules:
  commit_filtering:
    min_lines_changed: 10
    exclude_merge_commits: true
    exclude_automated_commits: true
    
  ai_assistance_patterns:
    code_quality_indicators:
      - perfect_error_handling_implementation
      - comprehensive_test_coverage_addition
      - documentation_generation_patterns
      - architectural_pattern_implementation
    
    productivity_indicators:
      lines_of_code_threshold: 500
      complexity_score_jump: 0.8
      commit_frequency_anomaly: "3x_normal_rate"
    
    message_quality_indicators:
      conventional_commits_adoption: sudden_appearance
      description_detail_level: significant_improvement
      technical_accuracy: beyond_typical_knowledge

2.5 FR-005: Copy-Paste Pattern Detection
2.5.1 Implementation Specification
class CopyPasteDetectionService {
  async detectCopyPastePatterns(content, context) {
    // 1. Generate content fingerprints
    const fingerprints = await this.generateFingerprints(content);
    
    // 2. Compare with known AI service response patterns
    const aiPatternMatch = await this.compareWithAIPatterns(fingerprints);
    
    // 3. Analyze formatting and structure indicators
    const structuralAnalysis = await this.analyzeStructure(content);
    
    // 4. Calculate similarity scores
    const similarityScore = await this.calculateSimilarity(content, context);
    
    return {
      hasCopyPastePattern: this.determineCopyPaste(aiPatternMatch, structuralAnalysis),
      confidence: this.calculateConfidence(aiPatternMatch, structuralAnalysis, similarityScore),
      sourceIndicators: aiPatternMatch,
      structuralEvidence: structuralAnalysis,
      riskAssessment: this.assessRisk(content, context)
    };
  }
  
  async generateFingerprints(content) {
    return {
      ngramFingerprints: await this.generateNGrams(content, [3, 4, 5]),
      semanticFingerprint: await this.generateSemanticEmbedding(content),
      stylometricFingerprint: await this.generateStylemetrics(content),
      structuralFingerprint: await this.generateStructuralPattern(content)
    };
  }
}

2.5.2 Acceptance Criteria
AC-005.1: System shall detect direct copy-paste from AI services
Identifies exact text matches with known AI response patterns
Detects partial text matches with high similarity scores (>85%)
Recognizes AI service-specific formatting and structure
Handles minor modifications to evade detection
AC-005.2: System shall analyze content formatting patterns
Detects sudden changes in writing style and quality
Identifies structured response formats typical of AI
Recognizes technical accuracy beyond user's expertise level
Flags comprehensive answers that appear immediately
AC-005.3: System shall maintain pattern database
Continuously updates AI response pattern database
Learns from confirmed positive and negative cases
Maintains version history of pattern detection rules
Supports manual pattern addition by security teams
2.5.3 Validation Rules
copy_paste_validation_rules:
  similarity_thresholds:
    exact_match: 1.0
    high_similarity: 0.85
    moderate_similarity: 0.70
    low_similarity: 0.50
    
  structural_indicators:
    formatting_patterns:
      - markdown_bullet_points
      - numbered_step_instructions
      - code_block_formatting
      - academic_citation_style
    
    linguistic_patterns:
      - formal_academic_tone
      - technical_precision_language
      - comprehensive_coverage_style
      - disclaimer_language_patterns
    
  detection_sensitivity:
    high_security_tenants: 0.70
    standard_tenants: 0.80
    low_sensitivity_tenants: 0.90

3. Pattern Recognition Rules
3.1 FR-008: AI Service Signature Maintenance
3.1.1 Implementation Specification
class AIServiceSignatureManager {
  async maintainSignatures() {
    // 1. Update signature database with latest AI service patterns
    await this.updateChatGPTSignatures();
    await this.updateGeminiSignatures();
    await this.updateClaudeSignatures();
    await this.updateLocalLLMSignatures();
    
    // 2. Validate signature effectiveness
    const effectiveness = await this.validateSignatures();
    
    // 3. Retire ineffective signatures
    await this.retireSignatures(effectiveness);
    
    // 4. Generate new signatures from recent data
    await this.generateNewSignatures();
    
    return {
      totalSignatures: await this.getSignatureCount(),
      effectiveness: effectiveness,
      lastUpdate: new Date()
    };
  }
  
  async updateChatGPTSignatures() {
    const signatures = {
      responsePatterns: [
        "As an AI language model developed by OpenAI",
        "I don't have access to real-time information",
        "I cannot browse the internet or access current data",
        "Based on my training data (with a cutoff of"
      ],
      
      structuralPatterns: [
        "numbered_list_with_detailed_explanations",
        "introduction_body_conclusion_format",
        "comprehensive_coverage_approach",
        "balanced_perspective_presentation"
      ],
      
      linguisticPatterns: [
        "formal_academic_register",
        "hedging_language_usage",
        "comprehensive_answer_style",
        "technical_precision_language"
      ]
    };
    
    await this.storeSignatures('chatgpt', signatures);
  }
}

3.1.2 Acceptance Criteria
AC-008.1: System shall maintain ChatGPT signatures
Recognizes GPT-3.5 and GPT-4 response patterns
Detects OpenAI-specific disclaimers and limitations
Identifies ChatGPT conversation formatting
Updates signatures when OpenAI changes response patterns
AC-008.2: System shall maintain Gemini signatures
Recognizes Google Bard/Gemini response patterns
Detects Google-specific safety and capability disclaimers
Identifies Gemini's structured response formatting
Handles Gemini's multimodal response indicators
AC-008.3: System shall support 20+ AI service signatures
Maintains comprehensive database of AI service patterns
Supports custom LLM signature addition
Handles enterprise AI service patterns (Azure OpenAI, etc.)
Automatically discovers new AI service patterns
3.1.3 Validation Rules
ai_signature_rules:
  signature_categories:
    response_patterns:
      weight: 0.4
      threshold: 0.8
      
    structural_patterns:
      weight: 0.3
      threshold: 0.7
      
    linguistic_patterns:
      weight: 0.2
      threshold: 0.6
      
    metadata_patterns:
      weight: 0.1
      threshold: 0.9
  
  signature_maintenance:
    update_frequency: weekly
    effectiveness_threshold: 0.7
    retirement_threshold: 0.3
    
  supported_services:
    - chatgpt: [gpt-3.5-turbo, gpt-4, gpt-4-turbo]
    - claude: [claude-3-sonnet, claude-3-opus, claude-3-haiku]
    - gemini: [gemini-pro, gemini-ultra]
    - local_llms: [llama2, mistral, codellama]

3.2 FR-009: Prompt Engineering Detection
3.2.1 Implementation Specification
class PromptEngineeringDetector {
  async detectPromptEngineering(content, context) {
    // 1. Analyze for prompt structure patterns
    const promptStructure = await this.analyzePromptStructure(content);
    
    // 2. Detect role-playing instructions
    const rolePlayingPatterns = await this.detectRolePlayingPatterns(content);
    
    // 3. Identify context-setting language
    const contextPatterns = await this.detectContextSetting(content);
    
    // 4. Analyze output formatting instructions
    const formattingInstructions = await this.detectFormattingInstructions(content);
    
    return {
      isPromptEngineering: this.determinePromptEngineering(
        promptStructure, rolePlayingPatterns, contextPatterns, formattingInstructions
      ),
      confidence: this.calculatePromptConfidence(promptStructure, rolePlayingPatterns),
      patterns: {
        structure: promptStructure,
        rolePlaying: rolePlayingPatterns,
        context: contextPatterns,
        formatting: formattingInstructions
      },
      riskScore: this.calculatePromptRiskScore(content, context)
    };
  }
  
  async analyzePromptStructure(content) {
    const patterns = {
      instructionPhrases: this.detectInstructionPhrases(content),
      taskDefinition: this.detectTaskDefinition(content),
      constraintSpecification: this.detectConstraints(content),
      exampleProvision: this.detectExamples(content)
    };
    
    return patterns;
  }
}

3.2.2 Acceptance Criteria
AC-009.1: System shall detect role-playing prompts
Identifies "Act as a [role]" instruction patterns
Recognizes persona adoption language
Detects expertise claim instructions
Flags professional role simulation requests
AC-009.2: System shall detect task-specific prompts
Recognizes document generation requests
Identifies analysis and summarization tasks
Detects code generation instructions
Flags creative writing prompts
AC-009.3: System shall detect advanced prompting techniques
Identifies chain-of-thought prompting
Recognizes few-shot learning examples
Detects prompt chaining techniques
Flags system manipulation attempts
3.2.3 Validation Rules
prompt_engineering_rules:
  instruction_patterns:
    role_playing:
      - "act as a"
      - "you are a"
      - "pretend to be"
      - "role-play as"
      
    task_definition:
      - "write a"
      - "generate"
      - "create"
      - "analyze"
      - "summarize"
      
    constraint_specification:
      - "make sure to"
      - "do not include"
      - "format as"
      - "structure using"
      
  advanced_techniques:
    chain_of_thought:
      - "think step by step"
      - "explain your reasoning"
      - "break down the problem"
      
    few_shot_learning:
      - "here are some examples"
      - "following this pattern"
      - "similar to these"
      
  risk_assessment:
    high_risk_prompts:
      - confidential_data_processing
      - competitor_analysis_requests
      - financial_projection_creation
      - legal_advice_generation

4. Data Classification Rules
4.1 FR-013: Data Sensitivity Classification
4.1.1 Implementation Specification
class DataClassificationService {
  async classifyData(content, context) {
    // 1. Apply classification rules in order of sensitivity
    const classifications = await Promise.all([
      this.classifyRestricted(content, context),
      this.classifyConfidential(content, context),
      this.classifyInternal(content, context),
      this.classifyPublic(content, context)
    ]);
    
    // 2. Determine highest classification level found
    const finalClassification = this.determineHighestClassification(classifications);
    
    // 3. Extract supporting evidence
    const evidence = await this.extractClassificationEvidence(content, finalClassification);
    
    return {
      classification: finalClassification.level,
      confidence: finalClassification.confidence,
      evidence: evidence,
      dataTypes: this.identifyDataTypes(content),
      complianceRequirements: this.getComplianceRequirements(finalClassification)
    };
  }
  
  async classifyRestricted(content, context) {
    const restrictedPatterns = {
      financialData: await this.detectFinancialData(content),
      personalData: await this.detectPII(content),
      tradeSecrets: await this.detectTradeSecrets(content),
      legalPrivileged: await this.detectLegalPrivilege(content)
    };
    
    const confidence = this.calculateRestrictedConfidence(restrictedPatterns);
    
    return {
      level: 'RESTRICTED',
      confidence: confidence,
      patterns: restrictedPatterns,
      trigger: this.identifyRestrictedTrigger(restrictedPatterns)
    };
  }
}

4.1.2 Acceptance Criteria
AC-013.1: System shall classify public data accurately
Identifies general business information safe for public disclosure
Recognizes marketing materials and public documentation
Handles publicly available industry information
Maintains 95%+ accuracy for public classification
AC-013.2: System shall classify internal data accurately
Identifies company-internal communications and documents
Recognizes operational data not intended for external sharing
Detects internal process documentation and procedures
Maintains 90%+ accuracy for internal classification
AC-013.3: System shall classify confidential data accurately
Identifies strategic business information and plans
Recognizes customer lists and business relationships
Detects financial performance data and projections
Maintains 85%+ accuracy for confidential classification
AC-013.4: System shall classify restricted data accurately
Identifies personally identifiable information (PII)
Recognizes financial account information and payment data
Detects trade secrets and intellectual property
Maintains 95%+ accuracy for restricted classification
4.1.3 Validation Rules
data_classification_rules:
  public_data:
    indicators:
      - marketing_materials
      - public_press_releases
      - published_documentation
      - general_industry_information
    confidence_threshold: 0.8
    
  internal_data:
    indicators:
      - employee_communications
      - internal_process_documentation
      - operational_procedures
      - internal_meeting_notes
    confidence_threshold: 0.7
    
  confidential_data:
    indicators:
      - strategic_business_plans
      - customer_relationship_data
      - financial_projections
      - competitive_analysis
    confidence_threshold: 0.8
    
  restricted_data:
    indicators:
      - personally_identifiable_information
      - financial_account_numbers
      - social_security_numbers
      - trade_secret_information
    confidence_threshold: 0.95
    
  data_type_patterns:
    pii_patterns:
      - ssn: '\d{3}-\d{2}-\d{4}'
      - credit_card: '\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}'
      - email: '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
      - phone: '\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}'
      
    financial_patterns:
      - bank_account: '\d{8,17}'
      - routing_number: '\d{9}'
      - tax_id: '\d{2}-\d{7}'
      - bitcoin_address: '[13][a-km-zA-HJ-NP-Z1-9]{25,34}'
      
    intellectual_property:
      - patent_numbers: 'US\d{7,8}[A-Z]\d?'
      - copyright_notices: '©\s*\d{4}'
      - trademark_symbols: '[™®]'
      - trade_secret_markers: 'proprietary|confidential|trade secret'

4.2 FR-014: Risk Score Assessment
4.2.1 Implementation Specification
class RiskScoreCalculator {
  async calculateRiskScore(incident, context) {
    // 1. Calculate base risk factors
    const dataClassificationRisk = this.calculateDataClassificationRisk(incident.dataClassification);
    const aiServiceRisk = this.calculateAIServiceRisk(incident.aiService);
    const userRisk = this.calculateUserRisk(incident.userId, context);
    const platformRisk = this.calculatePlatformRisk(incident.platform);
    
    // 2. Apply contextual multipliers
    const contextualMultipliers = await this.getContextualMultipliers(incident, context);
    
    // 3. Calculate composite risk score
    const baseScore = this.calculateBaseScore(
      dataClassificationRisk, aiServiceRisk, userRisk, platformRisk
    );
    
    const finalScore = this.applyMultipliers(baseScore, contextualMultipliers);
    
    return {
      finalScore: Math.min(100, Math.max(0, finalScore)),
      breakdown: {
        dataClassification: dataClassificationRisk,
        aiService: aiServiceRisk,
        user: userRisk,
        platform: platformRisk,
        multipliers: contextualMultipliers
      },
      severity: this.determineSeverity(finalScore),
      requiresImmediateAction: finalScore >= 90
    };
  }
  
  calculateDataClassificationRisk(classification) {
    const riskScores = {
      'PUBLIC': 10,
      'INTERNAL': 30,
      'CONFIDENTIAL': 60,
      'RESTRICTED': 90
    };
    
    return riskScores[classification] || 50;
  }
  
  calculateAIServiceRisk(aiService) {
    const serviceRisks = {
      'CHATGPT_FREE': 80,      // High risk: data used for training
      'CHATGPT_PLUS': 60,      // Medium-high: personal account
      'CHATGPT_ENTERPRISE': 40, // Medium: some data protection
      'CLAUDE_FREE': 75,       // High risk: limited data controls
      'CLAUDE_PRO': 55,        // Medium-high: personal account
      'GEMINI_FREE': 85,       // Very high: Google data integration
      'LOCAL_LLM': 20,         // Low risk: on-premises
      'UNKNOWN_AI': 95         // Highest risk: unknown data handling
    };
    
    return serviceRisks[aiService] || 70;
  }
}

4.2.2 Acceptance Criteria
AC-014.1: System shall calculate data sensitivity risk scores
Assigns risk scores based on data classification levels
Weights restricted data as highest risk (80-100 points)
Considers data volume and scope in risk calculation
Updates risk scores when classification changes
AC-014.2: System shall calculate AI service risk scores
Evaluates risk based on AI service data handling policies
Considers whether service uses data for training
Assesses enterprise vs. personal account usage
Factors in data residency and compliance features
AC-014.3: System shall calculate user behavior risk scores
Analyzes user's historical AI usage patterns
Considers user's access level and data permissions
Evaluates user's role and data handling responsibilities
Tracks repeat violations and policy adherence
AC-014.4: System shall generate composite risk scores
Combines multiple risk factors into single score (0-100)
Applies contextual multipliers for specific scenarios
Provides risk score breakdown for transparency
Triggers appropriate response based on score thresholds
4.2.3 Validation Rules
risk_scoring_rules:
  score_ranges:
    low_risk: 0-30
    medium_risk: 31-60
    high_risk: 61-80
    critical_risk: 81-100
    
  data_classification_weights:
    public: 0.1
    internal: 0.3
    confidential: 0.6
    restricted: 0.9
    
  ai_service_risk_factors:
    data_retention_policy: 0.3
    training_data_usage: 0.4
    enterprise_features: 0.2
    compliance_certifications: 0.1
    
  contextual_multipliers:
    repeat_offender: 1.5
    privileged_user: 1.3
    sensitive_department: 1.2
    after_hours_usage: 1.1
    bulk_data_sharing: 2.0
    
  severity_thresholds:
    immediate_action_required: 90
    escalation_required: 75
    monitoring_required: 50
    informational_only: 30

5. Reporting and Analytics Rules
5.1 FR-017: Executive Dashboard Generation
5.1.1 Implementation Specification
class ExecutiveDashboardService {
  async generateExecutiveDashboard(tenantId, timeRange, userRole) {
    // 1. Gather high-level metrics
    const metrics = await this.gatherExecutiveMetrics(tenantId, timeRange);
    
    // 2. Calculate trend analysis
    const trends = await this.calculateTrends(tenantId, timeRange);
    
    // 3. Generate risk assessment summary
    const riskSummary = await this.generateRiskSummary(tenantId, timeRange);
    
    // 4. Create compliance status overview
    const complianceStatus = await this.getComplianceStatus(tenantId);
    
    // 5. Format for executive consumption
    const dashboard = await this.formatExecutiveDashboard(
      metrics, trends, riskSummary, complianceStatus, userRole
    );
    
    return dashboard;
  }
  
  async gatherExecutiveMetrics(tenantId, timeRange) {
    return {
      shadowAIUsage: {
        totalIncidents: await this.getTotalIncidents(tenantId, timeRange),
        uniqueUsers: await this.getUniqueUsersWithViolations(tenantId, timeRange),
        dataVolume: await this.getDataVolumeShared(tenantId, timeRange),
        topPlatforms: await this.getTopPlatformsByUsage(tenantId, timeRange)
      },
      
      riskMetrics: {
        criticalIncidents: await this.getCriticalIncidents(tenantId, timeRange),
        averageRiskScore: await this.getAverageRiskScore(tenantId, timeRange),
        riskTrend: await this.getRiskTrend(tenantId, timeRange),
        topRiskUsers: await this.getTopRiskUsers(tenantId, timeRange)
      },
      
      complianceMetrics: {
        policyViolations: await this.getPolicyViolations(tenantId, timeRange),
        auditReadiness: await this.getAuditReadinessScore(tenantId),
        dataClassificationBreaches: await this.getClassificationBreaches(tenantId, timeRange),
        regulatoryRisks: await this.getRegulatoryRisks(tenantId, timeRange)
      }
    };
  }
}

5.1.2 Acceptance Criteria
AC-017.1: Dashboard shall display real-time shadow AI usage metrics
Shows total shadow AI incidents in selected time period
Displays unique users with AI usage violations
Presents volume of data shared with AI services
Updates metrics in real-time (within 5 minutes of new data)
AC-017.2: Dashboard shall show risk trend analysis
Displays risk score trends over time with visual charts
Shows distribution of incidents by risk severity
Presents top risk users and departments
Includes predictive risk indicators based on trends
AC-017.3: Dashboard shall provide compliance overview
Shows current compliance status for relevant regulations
Displays policy violation summary with categories
Presents audit readiness score and recommendations
Includes data breach risk assessment
AC-017.4: Dashboard shall support role-based views
Customizes displayed information based on user role
Provides drill-down capabilities for authorized users
Restricts sensitive information based on permissions
Supports export functionality for reporting needs
5.1.3 Validation Rules
executive_dashboard_rules:
  refresh_intervals:
    real_time_metrics: 5_minutes
    trend_analysis: 15_minutes
    compliance_status: 1_hour
    historical_data: 24_hours
    
  role_based_access:
    ciso:
      - all_metrics
      - detailed_user_information
      - compliance_details
      - export_capabilities
      
    compliance_officer:
      - compliance_metrics
      - policy_violations
      - audit_readiness
      - regulatory_risks
      
    executive:
      - high_level_metrics
      - trend_summaries
      - risk_overview
      - business_impact
      
  visualization_requirements:
    chart_types:
      - time_series_for_trends
      - heat_maps_for_risk_distribution
      - pie_charts_for_category_breakdown
      - bar_charts_for_comparisons
      
    interactivity:
      - drill_down_capabilities
      - time_range_selection
      - filter_by_department
      - export_to_pdf_excel

5.2 FR-018: Detailed Incident Reports
5.2.1 Implementation Specification
class IncidentReportService {
  async generateDetailedIncidentReport(incidentId, requestingUser) {
    // 1. Gather incident data
    const incident = await this.getIncidentDetails(incidentId);
    
    // 2. Collect related evidence
    const evidence = await this.gatherEvidence(incident);
    
    // 3. Perform timeline reconstruction
    const timeline = await this.reconstructTimeline(incident);
    
    // 4. Analyze user context and behavior
    const userAnalysis = await this.analyzeUserBehavior(incident.userId);
    
    // 5. Generate impact assessment
    const impactAssessment = await this.assessImpact(incident);
    
    // 6. Compile comprehensive report
    const report = await this.compileIncidentReport(
      incident, evidence, timeline, userAnalysis, impactAssessment, requestingUser
    );
    
    return report;
  }
  
  async gatherEvidence(incident) {
    const evidence = {
      originalContent: await this.getOriginalContent(incident),
      aiServiceIndicators: await this.getAIServiceEvidence(incident),
      userActivity: await this.getUserActivityEvidence(incident),
      platformContext: await this.getPlatformContext(incident),
      relatedIncidents: await this.findRelatedIncidents(incident)
    };
    
    // Ensure evidence preservation and chain of custody
    await this.preserveEvidence(evidence, incident.id);
    
    return evidence;
  }
  
  async reconstructTimeline(incident) {
    const events = await this.gatherTimelineEvents(incident);
    
    return events.map(event => ({
      timestamp: event.timestamp,
      action: event.action,
      actor: event.actor,
      platform: event.platform,
      significance: this.assessEventSignificance(event),
      evidence: event.evidenceLinks
    })).sort((a, b) => new Date(a.timestamp) - new Date(b.timestamp));
  }
}

5.2.2 Acceptance Criteria
AC-018.1: Reports shall include complete evidence chains
Contains original content that triggered the detection
Includes AI service detection evidence and confidence scores
Provides user activity context before and after incident
Maintains immutable evidence trail with timestamps
AC-018.2: Reports shall provide comprehensive timeline
Shows chronological sequence of events leading to incident
Includes user actions across all monitored platforms
Displays related activities that may indicate broader patterns
Provides clear event significance assessment
AC-018.3: Reports shall include impact assessment
Evaluates data sensitivity of information shared
Assesses potential business impact and risks
Provides regulatory compliance implications
Includes recommendations for remediation actions
AC-018.4: Reports shall support legal and compliance requirements
Maintains chain of custody for all evidence
Provides legally defensible documentation
Supports audit trail requirements
Includes necessary metadata for forensic analysis
5.2.3 Validation Rules
incident_report_rules:
  report_sections:
    executive_summary:
      - incident_overview
      - key_findings
      - risk_assessment
      - recommended_actions
      
    technical_details:
      - detection_methodology
      - evidence_analysis
      - timeline_reconstruction
      - user_behavior_analysis
      
    impact_assessment:
      - data_sensitivity_evaluation
      - business_risk_analysis
      - regulatory_implications
      - remediation_requirements
      
    evidence_appendix:
      - original_content_samples
      - detection_screenshots
      - audit_logs
      - supporting_documentation
      
  evidence_requirements:
    chain_of_custody:
      - evidence_collection_timestamp
      - collector_identification
      - storage_location_hash
      - access_log_maintenance
      
    data_integrity:
      - cryptographic_hashing
      - digital_signatures
      - tamper_evident_storage
      - version_control
      
  compliance_standards:
    legal_admissibility:
      - proper_authorization
      - evidence_preservation
      - documentation_standards
      - expert_testimony_support

6. Integration Rules
6.1 FR-023: Microsoft 365 Integration
6.1.1 Implementation Specification
class Microsoft365Integration {
  async initializeIntegration(tenantId, credentials) {
    // 1. Establish Microsoft Graph API connection
    const graphClient = await this.createGraphClient(credentials);
    
    // 2. Validate permissions and scopes
    await this.validatePermissions(graphClient, tenantId);
    
    // 3. Configure webhook subscriptions
    await this.setupWebhooks(graphClient, tenantId);
    
    // 4. Initialize historical data sync
    await this.initiateHistoricalSync(graphClient, tenantId);
    
    // 5. Register integration status
    await this.registerIntegration(tenantId, 'microsoft365', 'active');
    
    return {
      status: 'active',
      permissions: await this.getGrantedPermissions(graphClient),
      syncStatus: 'initializing',
      webhooksConfigured: true
    };
  }
  
  async processEmailData(tenantId, emailBatch) {
    const results = [];
    
    for (const email of emailBatch) {
      try {
        // 1. Extract and normalize email data
        const normalizedEmail = await this.normalizeEmailData(email);
        
        // 2. Apply detection algorithms
        const detectionResult = await this.detectAIUsage(normalizedEmail);
        
        // 3. Store results if AI usage detected
        if (detectionResult.hasAIUsage) {
          const incident = await this.createIncident(tenantId, normalizedEmail, detectionResult);
          results.push(incident);
          
          // 4. Trigger alerts if high risk
          if (incident.riskScore >= 80) {
            await this.triggerAlert(tenantId, incident);
          }
        }
        
        // 5. Update processing metrics
        await this.updateProcessingMetrics(tenantId, 'email', 'processed');
        
      } catch (error) {
        await this.handleEmailProcessingError(error, email, tenantId);
      }
    }
    
    return results;
  }
}

6.1.2 Acceptance Criteria
AC-023.1: Integration shall connect to Microsoft Graph API
Authenticates using OAuth 2.0 with proper scopes
Handles token refresh automatically
Supports both delegated and application permissions
Manages API rate limiting gracefully
AC-023.2: Integration shall process Exchange Online emails
Accesses user mailboxes with appropriate permissions
Processes inbox, sent items, and drafts folders
Handles email attachments and embedded content
Supports incremental sync for new messages
AC-023.3: Integration shall monitor Teams conversations
Connects to Microsoft Teams using Graph API
Processes chat messages and channel conversations
Handles file sharing and document collaboration
Respects Teams privacy and compliance settings
AC-023.4: Integration shall access SharePoint documents
Monitors document libraries for file changes
Processes document content for AI interaction indicators
Tracks document sharing and collaboration activities
Handles different file types and formats
6.1.3 Validation Rules
microsoft365_integration_rules:
  authentication:
    oauth_scopes:
      - Mail.Read
      - Chat.Read
      - Files.Read.All
      - Sites.Read.All
      - User.Read.All
      
    token_management:
      refresh_threshold: 5_minutes_before_expiry
      retry_attempts: 3
      backoff_strategy: exponential
      
  api_limits:
    graph_api:
      requests_per_second: 10
      requests_per_minute: 600
      batch_size: 20
      
    error_handling:
      rate_limit_retry: exponential_backoff
      authentication_failure: refresh_token
      permission_denied: notify_admin
      
  data_processing:
    email_processing:
      batch_size: 100
      concurrent_batches: 5
      retention_period: 90_days
      
    teams_processing:
      channel_types: [public, private_with_permission]
      message_types: [text, file_sharing, meeting_transcript]
      real_time_processing: true
      
  compliance:
    data_residency:
      respect_tenant_region: true
      cross_border_restrictions: enforce
      
    privacy:
      pii_detection: enabled
      content_anonymization: configurable
      opt_out_mechanisms: supported

6.2 FR-024: Slack Enterprise Grid Integration
6.2.1 Implementation Specification
class SlackEnterpriseIntegration {
  async initializeSlackIntegration(tenantId, enterpriseGridId, credentials) {
    // 1. Establish Slack Enterprise Grid connection
    const slackClient = await this.createSlackClient(credentials);
    
    // 2. Validate Enterprise Grid access
    await this.validateEnterpriseAccess(slackClient, enterpriseGridId);
    
    // 3. Discover workspaces and channels
    const workspaces = await this.discoverWorkspaces(slackClient, enterpriseGridId);
    
    // 4. Configure event subscriptions
    await this.setupEventSubscriptions(slackClient, tenantId);
    
    // 5. Initialize workspace monitoring
    await this.initializeWorkspaceMonitoring(slackClient, workspaces, tenantId);
    
    return {
      status: 'active',
      workspaces: workspaces.length,
      channelsMonitored: await this.getMonitoredChannelCount(tenantId),
      realTimeEnabled: true
    };
  }
  
  async processSlackMessage(tenantId, message, workspace, channel) {
    // 1. Normalize message data
    const normalizedMessage = await this.normalizeSlackMessage(message, workspace, channel);
    
    // 2. Apply content analysis
    const contentAnalysis = await this.analyzeMessageContent(normalizedMessage);
    
    // 3. Detect AI usage patterns
    const aiDetection = await this.detectAIUsageInMessage(normalizedMessage, contentAnalysis);
    
    // 4. Analyze user behavior patterns
    const behaviorAnalysis = await this.analyzeUserBehavior(
      normalizedMessage.userId, workspace.id, channel.id
    );
    
    // 5. Create incident if AI usage detected
    if (aiDetection.hasAIUsage) {
      const incident = await this.createSlackIncident(
        tenantId, normalizedMessage, aiDetection, behaviorAnalysis
      );
      
      // 6. Apply risk scoring
      incident.riskScore = await this.calculateSlackRiskScore(incident);
      
      // 7. Trigger appropriate responses
      await this.processSlackIncident(tenantId, incident);
      
      return incident;
    }
    
    return null;
  }
}

6.2.2 Acceptance Criteria
AC-024.1: Integration shall connect to Slack Enterprise Grid
Authenticates with proper Enterprise Grid permissions
Discovers all workspaces within the Enterprise Grid
Handles workspace addition/removal automatically
Manages API rate limits across multiple workspaces
AC-024.2: Integration shall monitor channel conversations
Processes public channels automatically
Accesses private channels with explicit permission
Handles direct messages with appropriate authorization
Supports real-time message processing via Events API
AC-024.3: Integration shall process file sharing activities
Monitors file uploads and sharing in channels
Analyzes shared documents for AI-generated content
Tracks external file sharing activities
Handles different file types and formats
AC-024.4: Integration shall respect Slack governance policies
Honors data loss prevention (DLP) settings
Respects retention policies and legal holds
Supports audit log requirements
Maintains compliance with Slack's terms of service
6.2.3 Validation Rules
slack_enterprise_integration_rules:
  authentication:
    oauth_scopes:
      - channels:read
      - chat:read
      - files:read
      - users:read
      - team:read
      
    enterprise_permissions:
      - enterprise_grid_access
      - cross_workspace_visibility
      - admin_consent_required
      
  api_management:
    rate_limits:
      tier_1_methods: 1_per_minute
      tier_2_methods: 20_per_minute
      tier_3_methods: 50_per_minute
      tier_4_methods: 100_per_minute
      
    error_handling:
      rate_limit_exceeded: queue_with_backoff
      invalid_auth: refresh_token
      insufficient_scope: request_additional_permissions
      
  data_processing:
    message_processing:
      real_time_via_events_api: true
      historical_sync_period: 90_days
      batch_processing_size: 200
      
    file_processing:
      supported_types: [pdf, docx, txt, md, csv]
      max_file_size: 100_mb
      virus_scanning: enabled
      
  compliance:
    data_governance:
      respect_retention_policies: true
      honor_legal_holds: true
      support_ediscovery: true
      
    privacy_controls:
      private_channel_access: explicit_consent
      dm_monitoring: admin_approved_only
      user_opt_out: configurable

7. User Management Rules
7.1 FR-029: Role-Based Access Control (RBAC)
7.1.1 Implementation Specification
class RBACService {
  async initializeRBAC(tenantId) {
    // 1. Create default roles and permissions
    await this.createDefaultRoles(tenantId);
    
    // 2. Set up permission inheritance
    await this.setupPermissionInheritance(tenantId);
    
    // 3. Configure role assignments
    await this.configureRoleAssignments(tenantId);
    
    // 4. Initialize audit logging
    await this.initializeAuditLogging(tenantId);
    
    return {
      defaultRoles: await this.getDefaultRoles(tenantId),
      permissions: await this.getAllPermissions(),
      auditingEnabled: true
    };
  }
  
  async checkPermission(userId, tenantId, resource, action) {
    // 1. Get user's roles
    const userRoles = await this.getUserRoles(userId, tenantId);
    
    // 2. Get permissions for each role
    const permissions = await this.getRolePermissions(userRoles);
    
    // 3. Check if any permission grants access
    const hasPermission = permissions.some(permission => 
      this.matchesPermission(permission, resource, action)
    );
    
    // 4. Log access attempt
    await this.logAccessAttempt(userId, tenantId, resource, action, hasPermission);
    
    return hasPermission;
  }
  
  async createDefaultRoles(tenantId) {
    const defaultRoles = [
      {
        name: 'Super Admin',
        description: 'Full system access and administration',
        permissions: ['*:*'],
        isSystemRole: true
      },
      {
        name: 'CISO',
        description: 'Chief Information Security Officer access',
        permissions: [
          'incidents:read', 'incidents:write', 'incidents:delete',
          'users:read', 'users:write',
          'reports:read', 'reports:generate',
          'settings:read', 'settings:write',
          'audit:read'
        ]
      },
      {
        name: 'Compliance Officer',
        description: 'Compliance and audit access',
        permissions: [
          'incidents:read',
          'reports:read', 'reports:generate',
          'audit:read',
          'compliance:read', 'compliance:write'
        ]
      },
      {
        name: 'Security Analyst',
        description: 'Security incident investigation',
        permissions: [
          'incidents:read', 'incidents:write',
          'reports:read',
          'investigations:read', 'investigations:write'
        ]
      },
      {
        name: 'IT Administrator',
        description: 'System configuration and user management',
        permissions: [
          'users:read', 'users:write',
          'integrations:read', 'integrations:write',
          'settings:read'
        ]
      },
      {
        name: 'Viewer',
        description: 'Read-only access to dashboards and reports',
        permissions: [
          'dashboard:read',
          'reports:read'
        ]
      }
    ];
    
    for (const role of defaultRoles) {
      await this.createRole(tenantId, role);
    }
  }
}

7.1.2 Acceptance Criteria
AC-029.1: System shall support hierarchical role structure
Implements role hierarchy with inheritance
Supports role composition and delegation
Allows custom role creation with permission assignment
Provides role template system for common configurations
AC-029.2: System shall enforce granular permissions
Controls access to specific resources and actions
Supports resource-level and field-level permissions
Implements dynamic permission evaluation
Provides permission debugging and testing tools
AC-029.3: System shall maintain audit trail
Logs all permission checks and access attempts
Records role assignments and modifications
Tracks permission changes and approvals
Supports audit report generation for compliance
AC-029.4: System shall support role delegation
Allows temporary role assignment with expiration
Supports emergency access procedures
Implements approval workflows for sensitive roles
Provides just-in-time access capabilities
7.1.3 Validation Rules
rbac_rules:
  role_hierarchy:
    super_admin:
      level: 0
      inherits_from: []
      permissions: ['*:*']
      
    ciso:
      level: 1
      inherits_from: []
      permissions:
        - 'incidents:*'
        - 'users:read'
        - 'users:write'
        - 'reports:*'
        - 'settings:*'
        - 'audit:read'
        
    compliance_officer:
      level: 2
      inherits_from: []
      permissions:
        - 'incidents:read'
        - 'reports:*'
        - 'audit:read'
        - 'compliance:*'
        
    security_analyst:
      level: 3
      inherits_from: []
      permissions:
        - 'incidents:read'
        - 'incidents:write'
        - 'reports:read'
        - 'investigations:*'
        
  permission_format:
    structure: 'resource:action'
    wildcards: ['*', 'read', 'write', 'delete', 'admin']
    
  access_control:
    session_timeout: 8_hours
    concurrent_sessions: 3
    failed_attempts_lockout: 5
    lockout_duration: 30_minutes
    
  audit_requirements:
    log_all_access_attempts: true
    retention_period: 7_years
    real_time_alerting: true
    compliance_reporting: automated

7.2 FR-030: Single Sign-On Integration
7.2.1 Implementation Specification
class SSOIntegrationService {
  async configureSAMLIntegration(tenantId, samlConfig) {
    // 1. Validate SAML configuration
    await this.validateSAMLConfig(samlConfig);
    
    // 2. Set up SAML identity provider
    const idpConfig = await this.setupSAMLIdP(tenantId, samlConfig);
    
    // 3. Configure attribute mapping
    await this.configureAttributeMapping(tenantId, samlConfig.attributeMapping);
    
    // 4. Test SAML integration
    const testResult = await this.testSAMLIntegration(tenantId, idpConfig);
    
    // 5. Enable SSO for tenant
    if (testResult.success) {
      await this.enableSSO(tenantId, 'SAML', idpConfig);
    }
    
    return {
      status: testResult.success ? 'active' : 'failed',
      protocol: 'SAML 2.0',
      idpEntityId: idpConfig.entityId,
      testResults: testResult
    };
  }
  
  async processOIDCAuthentication(tenantId, oidcToken) {
    // 1. Validate OIDC token
    const tokenValidation = await this.validateOIDCToken(oidcToken);
    
    if (!tokenValidation.valid) {
      throw new AuthenticationError('Invalid OIDC token');
    }
    
    // 2. Extract user information
    const userInfo = await this.extractUserInfo(oidcToken);
    
    // 3. Map user to tenant roles
    const userRoles = await this.mapUserRoles(tenantId, userInfo);
    
    // 4. Create or update user session
    const session = await this.createUserSession(tenantId, userInfo, userRoles);


