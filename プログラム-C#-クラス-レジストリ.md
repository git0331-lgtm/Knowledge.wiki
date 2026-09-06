```text
using System;
using Microsoft.Win32;

namespace TEST
{
    internal class RegistryHelper
    {
        /// <summary> Registry インスタンス作成 </summary>
        /// <param name="paramName"> (ハイブ) </param>
        /// <remarks> 指定可能ハイブ(呼び出し元) 　: HKEY_CLASSES_ROOT・HKEY_CURRENT_USER・HKEY_LOCAL_MACHINE </remarks>
        /// <returns> 指定されたハイブにアクセスする為のインスタンス(レジストリAPIアクセスハンドル) </returns>
        private static RegistryKey GetBaseRegistryKey(string regType)
        {
            switch (regType.ToUpper())
            {
                case "HKEY_CLASSES_ROOT":  return Microsoft.Win32.Registry.ClassesRoot;
                case "HKEY_CURRENT_USER":  return Microsoft.Win32.Registry.CurrentUser;
                case "HKEY_LOCAL_MACHINE": return Microsoft.Win32.Registry.LocalMachine;

                default:
                    throw new ArgumentException
                        ($"Invalid regType selected : {regType} must be HKEY_CLASSES_ROOT・HKEY_CURRENT_USER・HKEY_LOCAL_MACHINE.");
            }
        }


        /// <summary> レジストリ書込み </summary>
        /// <param name="paramName"> (ハイブ, データ型, パス, キー名, 値) </param>
        /// <remarks> 指定可能ハイブ(呼び出し元) 　: HKEY_CLASSES_ROOT・HKEY_CURRENT_USER・HKEY_LOCAL_MACHINE </remarks>
        /// <remarks> 指定可能データ型(呼び出し元) : STRING・DWORD(2,147,483,648 ～ 2,147,483,647)・BINARY </remarks>
        internal static void Write(string regType, string dataType, string keyPath, string keyName, object value)
        {
            using (var regkey = GetBaseRegistryKey(regType).CreateSubKey(keyPath))
            {
                if (regkey != null)
                {
                    switch (dataType.ToUpper())
                    {
                        case "STRING": regkey.SetValue(keyName, value as string); break;
                        case "DWORD":  regkey.SetValue(keyName, Convert.ToInt32(value)); break;
                        case "BINARY": regkey.SetValue(keyName, (byte[])value); break;
                        
                        default: throw new InvalidOperationException
                                ($"Invalid dataType selected : {dataType} must be STRING・DWORD(2,147,483,648 ～ 2,147,483,647)・BINARY.");
                    }
                }
                else
                {
                    throw new InvalidOperationException("Failed to create or open registry key.");
                }
            }
        }


        /// <summary> レジストリ読込み </summary>
        /// <param name="paramName"> (ハイブ, データ型, パス, キー名) </param>
        /// <remarks> 指定可能ハイブ(呼び出し元) 　: HKEY_CLASSES_ROOT・HKEY_CURRENT_USER・HKEY_LOCAL_MACHINE </remarks>
        /// <remarks> 指定可能データ型(呼び出し元) : STRING・DWORD(2,147,483,648 ～ 2,147,483,647)・BINARY </remarks>
        /// <returns> レジストリキーの値(object型) </returns>
        internal static object Read(string regType, string dataType, string keyPath, string keyName)
        {
            using (var regkey = GetBaseRegistryKey(regType).OpenSubKey(keyPath))
            {
                if (regkey == null)
                {
                    throw new InvalidOperationException
                        ($"Invalid keyPath selected: {keyPath} does not exist.");
                }

                object value;
                switch (dataType.ToUpper())
                {
                    case "STRING": value = regkey.GetValue(keyName, null); break;
                    case "DWORD" : value = regkey.GetValue(keyName, null); break;
                    case "BINARY": value = regkey.GetValue(keyName, null); break;

                    default: throw new InvalidOperationException
                            ($"Invalid dataType selected : {dataType} must be STRING・DWORD(2,147,483,648 ～ 2,147,483,647)・BINARY.");
                }

                if (value == null)
                {
                    throw new InvalidOperationException 
                        ($"Invalid keyName selected : {keyName} does not exist.");
                }
                else
                {
                    return value;
                }
            }
        }
    }
}
```