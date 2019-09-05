.info.yml
```
configure: authorization.smtp_settings
```


.routing.yml
```
authorization.smtp_settings:
  path: '/admin/config/smtp'
  defaults:
    _form: '\Drupal\authorization\Form\SMTPForm'
    _title: 'Configure your SMTP settings here'
  requirements:
    _permission: 'administer site configuration'
```


```java
<?php

namespace Drupal\authorization\Form;

use Drupal\Core\Form\ConfigFormBase;
use Drupal\Core\Form\FormStateInterface;

class SMTPForm extends ConfigFormBase {


  /**
   * {@inheritdoc}
   */
  public function getFormId() {
    return 'authorization_smtp_settings';
  }

  /**
   * {@inheritdoc}
   */
  protected function getEditableConfigNames() {
    return ['authorization.smtp.config'];
  }

  /**
   * {@inheritdoc}
   */
  public function buildForm(array $form, FormStateInterface $form_state) {
    $config = $this->config('authorization.smtp.config');
    $form['host'] = array(
      '#type' => 'textfield',
      '#title' => $this->t('Host'),
      '#description' => $this->t('The address of your outgoing SMTP server.'),
      '#default_value' => $config->get('host'),
    );

    $form['port'] = array(
      '#type' => 'number',
      '#title' => $this->t('Port'),
      '#description' => $this->t('Please provide the salutation you want to use.'),
      '#default_value' => $config->get('port'),
    );

    $form['username'] = array(
      '#type' => 'textfield',
      '#title' => t('Username'),
      '#default_value' => $config->get('username'),
    );

    $form['password'] = array(
      '#type' => 'textfield',
      '#title' => t('Password'),
      '#default_value' => $config->get('password'),
    );

    $form['smtp_from_email_address'] = array(
      '#type' => 'textfield',
      '#title' => t('Smtp from email address'),
      '#default_value' => $config->get('smtp_from_email_address'),
    );

    $form['smtp_from_name'] = array(
      '#type' => 'textfield',
      '#title' => t('Smtp from name'),
      '#default_value' => $config->get('smtp_from_name'),
    );

    $form['encryption'] = [
      '#type' => 'select',
      '#title' => $this->t('encryption'),
      '#options' => [
        '1' => $this->t('None'),
        '2' => $this->t('SSL'),
        '3' => $this->t('TLS'),
      ],
      '#default_value' => $config->get('encryption'),
    ];


    return parent::buildForm($form, $form_state);
  }

  /**
   * {@inheritdoc}
   */
  public function submitForm(array &$form, FormStateInterface $form_state) {
    $values = $form_state->getValues();
    $this->config('authorization.smtp.config')
      ->set('host', $form_state->getValue('host'))
      ->set('port', $form_state->getValue('port'))
      ->set('username', $form_state->getValue('username'))
      ->set('password', $form_state->getValue('password'))
      ->set('smtp_from_email_address', $form_state->getValue('smtp_from_email_address'))
      ->set('smtp_from_name', $form_state->getValue('smtp_from_name'))
      ->set('encryption', $form_state->getValue('encryption'))
      ->save();

    drupal_flush_all_caches();

    parent::submitForm($form, $form_state);
  }
}

```